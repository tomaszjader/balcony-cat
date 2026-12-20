# BalconyCat

[Koty na balkonie](https://tomaszjader.github.io/balcony-cat/) · [English](https://tomaszjader.github.io/balcony-cat/en/) · [简体中文](https://tomaszjader.github.io/balcony-cat/zh/)

Rudy i Frak prowadzą wieczorny dyżur na szóstym piętrze. To fikcyjna opowieść z serii BalconyFarm, BalconyCow i BalconyPig.

## Jak działa strona

- Przewijanie steruje wyciszonym filmem w obie strony. „Posłuchaj” odtwarza go z dźwiękiem. Przy włączonym ograniczeniu ruchu film jest pobierany dopiero na żądanie.
- Wybór Rudego lub Fraka przywraca ustawienia jego drzemek na czas bieżącej wizyty. Liczba dni jest wspólna dla obu kotów.
- Kalkulator dla jednego kota mnoży liczbę drzemek dziennie przez długość jednej drzemki i liczbę dni. Maksymalne ustawienia odpowiadają 24 godzinom w ciągu doby. Wynik nie opisuje zapotrzebowania kota na sen.
- Formularz lokalnie przygotowuje treść do skopiowania lub otwarcia w aplikacji pocztowej. Wiadomość wysyła użytkownik. Adres odbiorcy jest w plikach HTML i app.js.
- Film i zdjęcia z Higgsfielda są w katalogu assets. Kroje DM Sans i Fraunces wraz z licencjami SIL Open Font License są w katalogu fonts.

## Uruchomienie

Uruchom `python3 -m http.server 8000` w katalogu głównym i otwórz http://localhost:8000/. Strona nie wymaga kompilacji, kluczy API ani instalowania pakietów.

GitHub Pages publikuje katalog główny gałęzi `main`. Polska strona jest w katalogu głównym, angielska w `en/`, a chińska uproszczona w `zh/`. Wersje współdzielą style.css i app.js. Przy zmianach treści zachowaj wspólne identyfikatory sekcji we wszystkich trzech plikach HTML.
