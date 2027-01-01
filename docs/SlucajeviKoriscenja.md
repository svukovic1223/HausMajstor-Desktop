# Slučajevi korišćenja - HausMajstor Desktop

Desktop aplikacija za upravljanje održavanjem poslovnih objekata. Menadžer evidentira zadatke održavanja (kvarovi, popravke, servisi) po lokacijama i dodeljuje ih izvođačima. HausMajstor (interni izvođač) vidi zadatke dodeljene njemu i ažurira njihov status. Administrator vodi evidenciju izvođača i lokacija i zatvara završene zadatke.

![Use case dijagram](UseCaseDijagram.png)

## Korisničke uloge (akteri)

| Akter | Opis |
|---|---|
| **Menadžer** | Prijavljuje se na sistem, pregleda, dodaje, menja i briše zadatke, dodaje komentare, izvozi i uvozi zadatke i pravi PDF izveštaj. |
| **Administrator** | Ima sve mogućnosti menadžera (generalizacija aktera). Pored toga upravlja izvođačima i lokacijama. |
| **HausMajstor** | Interni izvođač sa nalogom. Vidi samo zadatke dodeljene njemu, menja njihov status (U procesu -> Realizacija -> Završeno) i dodaje komentare. |

Prijava na sistem je **preduslov** za sve ostale slučajeve korišćenja, zato nije povezana relacijom "include".

## Pregled slučajeva korišćenja

| ID | Naziv | Akter | Kratak opis |
|---|---|---|---|
| UC-01 | Prijavi se na sistem | Menadžer, Administrator, HausMajstor |	Korisnik unosi korisničko ime i lozinku. Sistem proverava podatke i otvara glavni prozor u skladu sa ulogom. |
| UC-02 | Pregledaj i pretraži zadatke | Menadžer | Korisnik vidi tabelu svih zadataka, pretražuje ih po nazivu, filtrira po statusu i lokaciji i sortira po datumu ili prioritetu. |
| UC-03 | Dodaj zadatak | Menadžer | Korisnik unosi naziv, opis, lokaciju, prioritet i (opciono) izvođača. Sistem proverava podatke i čuva novi zadatak sa statusom "Novo". |
| UC-04 | Izmeni zadatak | Menadžer | Korisnik bira zadatak iz tabele, menja podatke (npr. status ili izvođača) i čuva izmene. |
| UC-05 | Obriši zadatak | Menadžer | Korisnik bira zadatak i potvrđuje brisanje. Brišu se i svi komentari tog zadatka. |
| UC-06 | Dodaj komentar na zadatak | Menadžer, HausMajstor | U detaljima zadatka korisnik upisuje komentar. Sistem ga čuva sa imenom autora i vremenom. |
| UC-07 | Uvezi zadatke iz JSON fajla | Menadžer | Korisnik bira JSON fajl. Sistem učitava zadatke i dodaje ispravne u bazu. |
| UC-08 | Upravljaj izvođačima | Administrator | Dodavanje, izmena i brisanje izvođača (firme ili interni radnici). |
| UC-09 | Upravljaj lokacijama | Administrator | Dodavanje, izmena i brisanje lokacija (poslovnih objekata). |
| UC-10 | Izvezi zadatke (JSON/XML) | Menadžer | "extend" UC-02: prikazani zadaci se čuvaju u JSON ili XML fajl. |
| UC-11 | Generiši PDF izveštaj | Menadžer | "extend"> UC-02: od prikazanih zadataka pravi se PDF izveštaj. |
| UC-12 | Proveri podatke zadatka | - | "include" iz UC-03 i UC-04: obavezna provera unetih podataka pre čuvanja. |
| UC-13 | Pregledaj dodeljene zadatke | HausMajstor | Korisnik vidi samo zadatke čiji je on izvođač, sortiranje po prioritetu. |
| UC-14 | Promeni status zadatka | HausMajstor | Korisnik pomera zadatak na sledeći status: Novo -> U procesu -> Realizacija -> Završeno. |

## Poslovna pravila

- Zadatak mora imati **naziv** (najviše 100 karaktera), **lokaciju** i **prioritet**.
- Novi zadatak uvek dobija status **Novo** i današnji datum kreiranja.
- Zadatak sa statusom **Završeno** ili **Zatvoreno** mora imati dodeljenog izvođača.
- **Brisanje zadatka** briše i sve njegove komentare (komentar ne postoji bez zadatka).
- **Brisanje izvođača** ne briše zadatke: zadaci ostaju bez dodeljenog izvođača.
- **Lokacija ne može da se obriše** dok postoje zadaci na njoj. Sistem prikazuje poruku o grešci.
- Samo **Administrator** može da upravlja izvođačima i lokacijama.
- **HausMajstor** vidi i menja samo zadatke koji su dodeljeni njemu. Status može da pomera samo unapred, do **Završeno**.  
- Samo **Administrator** može da zadatak prebaci u status **Zatvoreno** (posle pregleda završenog posla).
- Nalog HausMajstora je vezan za jednog internog izvođača (izvođač sa oznakom *interni*).

---

## UC-01: Prijavi se na sistem

| | |
|---|---|
| **Cilj** | Korisnik dobija pristup aplikaciji u skladu sa svojom ulogom. |
| **Primarni akter** | Menadžer, Administrator, HausMajstor |
| **Okidač** | Korisnik pokreće aplikaciju. |
| **Preduslovi** | Korisnik postoji u sistemu i nalog mu je aktivan. |

**Glavni uspešni tok**
1. Korisnik pokreće aplikaciju.
2. Sistem prikazuje prozor za prijavu.
3. Korisnik unosi korisničko ime i lozinku i klikne "Prijavi se".
4. Sistem proverava da li korisnik postoji i da li je lozinka ispravna.
5. Sistem pamti prijavljenog korisnika i otvara glavni prozor. Kartice "Izvođači" i "Lokacije" vidljive su samo administratoru, a HausMajstor vidi samo karticu "Moji zadaci".

**Alternativni tokovi i izuzeci**
- **A1 (korak 3):** Polje je prazno - dugme "Prijavi se" je onemogućeno.
- **A2 (korak 4):** Pogrešno korisničko ime ili lozinka - sistem prikazuje poruku "Pogrešno korisničko ime ili lozinka" i ostaje na prozoru za prijavu.
- **A3 (korak 4):** Nalog nije aktivan - sistem prikazuje poruku "Nalog je deaktiviran".

**Postuslov uspeha:* Korisnik je prijavljen i vidi glavni prozor.
**Stanje pri neuspehu:** Korisnik nije prijavljen, ništa se ne menja.

---

## UC-03: Dodaj zadatak

| | |
|---|---|
| **Cilj** | Evidentirati novi problem ili posao održavanja na nekoj lokaciji. |
| **Primarni akter** | Menadžer |
| **Okidač** | Korisnik klikne "Novi zadatak". |
| **Preduslovi** | Korisnik je prijavljen. U sistemu postoji bar jedna lokacija. |

**Glavni uspešni tok**
1. Korisnik klikne "Novi zadatak".
2. Sistem prazni formu sa detaljima zadatka.
3. Korisnik unosi naziv i opis, bira lokaciju, prioritet i (opciono) izvođača.
4. Korisnik klikne "Sačuvaj".
5. Sistem proverava podatke (UC-12).
6. Sistem čuva zadatak sa statusom "Novo", današnjim datumom i prijavljenim korisnikom kao autorom.
7. Sistem dodaje zadatak u tabelu i prikazuje poruku "Zadatak je sačuvan".

**Alternativni tokovi i izuzeci**
- **A1 (korak 5):** Naziv je prazan ili duži od 100 karaktera - sistem prikazuje poruku i ne čuva zadatak.
- **A2 (korak 5):** Lokacija ili prioritet nisu izabrani - sistem prikazuje poruku i ne čuva zadatak.
- **A3 (korak 6):** Greška pri radu sa bazom - sistem prikazuje razumljivu poruku o grešci.

**Postuslov uspeha:* Novi zadatak je sačuvan u bazi i vidi se u tabeli.
**Stanje pri neuspehu:** Zadatak nije sačuvan, uneti podaci ostaju u formi da bi korisnik mogao da ih ispravi.

---

## UC-05: Obriši zadatak

| | |
|---|---|
| **Cilj** | Ukloniti zadatak koji je unet greškom ili više nije potreban. |
| **Primarni akter** | Menadžer |
| **Okidač** | Korisnik klikne "Obriši". |
| **Preduslovi** | Korisnik je prijavljen i izabrao je zadatak u tabeli. |

**Glavni uspešni tok**
1. Korisnik bira zadatak u tabeli i klikne "Obriši".
2. Sistem traži potvrdu: "Da li sigurno želite da obrišete zadatak i sve njegove komentare?".
3. Korisnik potvrđuje.
4. Sistem briše zadatak i sve njegove komentare.
5. Sistem uklanja zadatak iz tabele.

**Alternativni tokovi i izuzeci**
- **A1 (korak 1):** Nijedan zadatak nije izabran - dugme "Obriši" je onemogućeno.
- **A2 (korak 3):** Korisnik odustaje - ništa se ne briše.

**Postuslov uspeha:* Zadatak i njegovi komentari više ne postoje u bazi.
**Stanje pri neuspehu:** Zadatak ostaje nepromenjen.