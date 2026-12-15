# Zasady rozwijania skryptu

Cały projekt, repozytorium Git i pliki robocze znajdują się w podfolderze
`projekt/`; dokument główny względem tego katalogu: `latex/main.tex`.
W katalogu nadrzędnym przedmiotu pozostają wyłącznie folder `projekt/`
i dwa PDF-y: `Teoria-miary.pdf` (bez oznaczeń wykładów)
oraz `Teoria-miary-wyklady.pdf` (z oznaczeniami początków wykładów).
Ten sam układ obowiązuje w głównym katalogu repozytorium na GitHubie.
Repozytorium obejmuje katalog przedmiotu, a lokalne metadane Git pozostają
w `projekt/.git` z ustawieniem `core.worktree=../..`.
Polecenia Git wykonuj z folderu `projekt/` (lub przez `git -C projekt ...`).
Nie przenoś ponownie katalogu głównego repozytorium do folderu `projekt/`.

- Przepisuj dostarczone notatki i zdjęcia po polsku do odpowiednich rozdziałów.
- Rozdział 0 „Podstawowe pojęcia” obejmuje sekcje 0.1–0.4: odcinki
  i prostokąty, prostą rozszerzoną, granice ciągów zbiorów oraz ich przykłady.
  Rozdział 1 „Struktury na zbiorach” zaczyna się od definicji
  ciała i sigma-ciała. Granice wykładów są niezależne od granic rozdziałów.
- Rozdział 2 „Miara” zaczyna się od funkcji zbioru i addytywności.
  Wykład 4 obejmuje sekcje 1.11–1.12 o zbiorach borelowskich, a następnie
  początek rozdziału 2. Zdjęcia IMG_6933–IMG_6944 mają ustaloną kolejność.
- Wykład 5 zaczyna się od ciągłości miary w sekcji 2.4, po czerwonej kresce
  w nowych notatkach. Pozostaje w rozdziale 2, z ciągłą numeracją elementów.
- Wykład 6 zaczyna się przed sekcją 2.8, po czerwonej kresce za dowodem
  podaddytywności miary zewnętrznej. Obejmuje też miary zewnętrzne,
  warunek Carathéodory'ego i własności miary Lebesgue'a (sekcje 2.9–2.11).
- Wykład 7 zaczyna się od dystrybuant miar w sekcji 2.12.
  Nagłówek „Funkcje mierzalne” z IMG_7026 rozpoczyna rozdział 3.
  Zachowuj normalizację dystrybuant z tablicy: granica w zerze z lewej
  wynosi zero, a F_mu(0)=mu({0}); nie zastępuj jej konwencją probabilistyczną.
  Materiały kończą się dowodem mierzalności f+c i cf, po przypadku c=0.
- Wykład 8 zaczyna się od kontynuacji dowodu twierdzenia o działaniach
  w sekcji 3.3: suma, różnica, iloczyn i iloraz. Dalej obejmuje sekcje
  3.4–3.6: kresy i granice, funkcje borelowskie i złożenia, prawie wszędzie.
  Nagłówek „Całka Lebesgue'a” z IMG_7086 rozpoczyna rozdział 4
  „Całka Lebesgue'a - konstrukcja”.
  Wykład kończy się definicją całki mierzalnej funkcji prostej w postaci
  kanonicznej i równością całki funkcji charakterystycznej z miarą zbioru.
- Wykład 9 kontynuuje rozdział 4 w sekcjach 4.4–4.7: niezależność całki
  funkcji prostej od zapisu (także na nakładających się zbiorach), jej
  własności, całka po zbiorze oraz drugi etap dla funkcji nieujemnych.
  PMN oznacza funkcje proste mierzalne nieujemne, MN funkcje mierzalne
  nieujemne. Twierdzenie o addytywności na etapie drugim jest na tablicy
  sformułowane bez dowodu; nie dopisuj tu dalszych twierdzeń z teorii całki.
- Rozdział 4 „Całka Lebesgue'a - konstrukcja” kończy się sekcją 4.11
  „Całka funkcji mierzalnej: etap trzeci”, wraz z jej definicjami i dowodami.
  Rozdział 5 „Całka Lebesgue'a - własności” zaczyna się sekcją
  „Własności całki funkcji całkowalnej”. Liczniki elementów matematycznych
  resetują się na początku rozdziału 5 zgodnie z ogólną regułą.
- Nie przywracaj usuniętych znaczników „Limbo” ani ich wpisów w spisie treści.
- Wykład 14 kończy się sformułowaniami twierdzeń 5.11-5.13 i schematem
  zależności z IMG_7321. Wykład 15 zaczyna się od ich dowodów z
  IMG_7332-IMG_7337 i kontynuuje podpunkt 5.13.5. Zachowuj dowody z tablicy:
  lemat Fatou dla wskaźników dopełnień, bezpośrednie oszacowanie ogonów
  szeregu i pomocniczy fakt o podciągach ciągu liczbowego. Nie powtarzaj
  sformułowań twierdzeń na początku wykładu 15.
- Zbieżność według miary tworzy jeden podrozdział 5.13 „Zbieżność ciągów
  funkcji według miary” z pięcioma podpunktami 5.13.1-5.13.5: rodzaje
  zbieżności, definicja i przykłady; własności; kontrprzykład dla iloczynów;
  ciągi podstawowe; związki ze zbieżnością prawie wszędzie wraz z dowodami.
  Podpunkty pokazuj także w spisie treści. Granice wykładów pozostają
  niezależne od tego podziału, a liczniki elementów są ciągłe w rozdziale 5.
- Wykład 16 z 9 grudnia rozpoczyna rozdział 6 „Przestrzenie produktowe”,
  zgodnie z nagłówkiem na IMG_7387. Obejmuje sekcje 6.1-6.4. Zachowuj
  rozróżnienie między rodziną prostokątów A boxtimes B a sigma-ciałem
  A otimes B. Materiały kończą się dowodem twierdzenia o generatorach
  z IMG_7394-IMG_7395; wcześniej jest jego zastosowanie do zbiorów
  borelowskich. Nie dopisuj jeszcze miary produktowej ani twierdzeń
  o całkach iterowanych bez kolejnych materiałów.
- Zachowuj PL Roman 12 pt, klasyczny skład oraz czarne, klikalne odnośniki.
- Stosuj `\pagestyle{plain}`: numery stron wyśrodkowane na dole,
  bez nagłówków z nazwami rozdziałów.
- Pierwszą stronę obu wariantów stanowi wspólna graficzna okładka
  `grafika/okladka.pdf`, składana z `grafika/okladka.tex` i gotowej ilustracji
  `grafika/okladka-kreskowkowa.png`. Postać patrzy w górę; napis
  „PRAWDZIWE σ-CIAŁO” jest wielkimi literami na cokole. Mędrzec
  w granatowej szacie mówi „Wyjątkowo zadał Pan dobre pytanie...”.
  Po okładce umieszczaj stronę
  z tytułem „Teoria miary” i informacją właściwą dla wariantu, przed spisem treści.
- W repozytorium przechowuj wyłącznie zatwierdzoną okładkę. Podglądy
  i robocze materiały do okładki trzymaj w ignorowanym folderze `build/`.
- Nie umieszczaj w skrypcie informacji o dacie otrzymania materiałów.
- Utrzymuj oba PDF-y z jednej wspólnej treści. Wersję z chronologią buduje
  `latex/main-wyklady.tex`, zwykłą wersję buduje `latex/main.tex`.
- Czerwona falowana kreska w notatkach oznacza początek kolejnego wykładu.
  Wstawiaj tam `\poczatekwykladu{numer}`; znacznik jest widoczny tylko
  w wersji z chronologią, także w spisie treści. Nie resetuje liczników.
  Nie wyznaczaj nowych granic wyłącznie na podstawie dat plików.
- Niebieska falowana kreska oznacza brak w notatkach, nie granicę wykładu.
  Porównuj całe notatki ze zdjęciami także poza oznaczonymi miejscami.
  Uwzględniaj pominięte przykłady z tablicy; uzasadniaj ich własności,
  ale nie dodawaj przykładów ani tematów spoza dostarczonych materiałów.
- Definicje, przykłady, twierdzenia, fakty, lematy, wnioski i uwagi mają osobne
  liczniki ciągłe przez cały rozdział, resetowane wyłącznie przy `\chapter`.
  Sekcje i podsekcje nie resetują liczników. Numer ma postać `rozdział.numer`,
  np. Definicja 1.1, Definicja 1.2 oraz osobno Przykład 1.1, Przykład 1.2.
- Oryginalne materiały kopiuj do `materialy/RRRR-MM-DD/`; nie usuwaj ich z Pobranych.
- Wszystkie rysunki i ich edytowalne źródła umieszczaj osobno w `grafika/`.
  Stosuj `\label`, `\ref` i względne ścieżki.
- Nie zgaduj nieczytelnych treści; zapisuj istotne niejasności w opisie materiałów
  i wyjaśniaj je z użytkownikiem. Nie dopisuj nowych tematów bez materiałów.
- Po każdej zmianie uruchom `kompiluj.ps1`, sprawdź odnośniki i wygląd PDF-a.
  Oba najnowsze PDF-y mają być dostępne obok folderu `projekt/` i wersjonowane
  w głównym katalogu repozytorium. Nie twórz dodatkowych kopii w projekcie.
- Wersjonuj źródła, materiały, grafikę i aktualne PDF-y. Repozytorium
  `https://github.com/szymongazinski/teoria-miary-skrypt` ma być PUBLICZNE,
  zgodnie z poleceniem użytkownika. Ta zasada obowiązuje także przy przyszłych
  edycjach.
  Nie zmieniaj widoczności bez nowego, wyraźnego polecenia użytkownika.
  Przed wysłaniem zmian sprawdzaj widoczność.
- Stosuj wyłącznie oficjalne, krótkie komunikaty commitów w formie bezosobowej:
  `dodano wykład N` przy dodaniu wykładu, a `Poprawki stylistyczne` przy
  pozostałych zmianach. Nie dodawaj rozwinięcia ani szczegółowych opisów.

## EasyShut

Nie przewiduj czasu ukończenia przez ustawianie czasowego wyłączenia.
Po pracy pozostaw komputer włączony. Wyłączenie wymaga nowego wyraźnego
polecenia użytkownika. Nie zamykaj głównego okna EasyShut, bo kończy to
blokadę usypiania.

