# pgAdmin 4 v8.14 (Windows x64) - Split ZIP Parts

Enthält den offiziellen Installer `pgadmin4-8.14-x64.exe`, aufgeteilt in ZIP-Teile mit jeweils unter 10 MB.

## Inhalt
- `pgadmin4-8.14-x64-split.z01` ... `pgadmin4-8.14-x64-split.z20`
- `pgadmin4-8.14-x64-split.zip` (letzter Teil)
- `SHA256SUMS.txt` (Original-EXE Hash)
- `SHA256SUMS_SPLIT.txt` (Hashes aller Split-Dateien)

Originalquelle:
- https://ftp.postgresql.org/pub/pgadmin/pgadmin4/v8.14/windows/pgadmin4-8.14-x64.exe

Original-EXE SHA256:
- `5f1bb9e6f382964acbb90156c2f38b7800b02d77cf6934f73b826240ed004110`

## Wiederherstellen

### Windows (7-Zip, empfohlen)
1. Alle Dateien im selben Ordner lassen.
2. Rechtsklick auf `pgadmin4-8.14-x64-split.zip` → 7-Zip → **Extract Here**.
3. Ergebnis: `pgadmin4-8.14-x64.exe`.

### Linux/macOS (mit zip + unzip)
```bash
zip -s 0 pgadmin4-8.14-x64-split.zip --out pgadmin4-8.14-x64-reconstructed.zip
unzip pgadmin4-8.14-x64-reconstructed.zip
sha256sum pgadmin4-8.14-x64.exe
```
Der SHA256-Wert muss mit oben übereinstimmen.
