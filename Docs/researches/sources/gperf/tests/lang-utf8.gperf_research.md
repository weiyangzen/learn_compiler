# Research: sources/gperf/tests/lang-utf8.gperf

## Purpose

This fixture tests lookup over human-readable UTF-8 language names. It exists to validate 8-bit cleanliness and preservation of multibyte text in generated tables.

## Important APIs/data structures

The table type is the same `struct language` shape used by the UCS-2 variant: `foreign_name`, `english_name`, and `locale`. The keys are visible UTF-8 words such as `Français`, `Ελληνικά`, and `日本語`.

## Control flow

`Makefile.in` generates a table with `gperf -k1 -t -I -K foreign_name`, compiles it with `test.c`, strips the metadata columns from this fixture with `sed`, and verifies that each visible language name resolves.

## Dependencies

It depends on gperf, `test.c`, shell text processing via `sed`, and the expected file `lang-utf8.exp`.

## Integration points

The file is the readable Unicode counterpart to `lang-ucs2.gperf` and is covered by the dedicated `check-lang-utf8` target.

## Risks

Encoding damage is the primary risk. Editors or transports that reinterpret UTF-8 bytes can break the corpus even if the file still looks plausible in some locales.

## Test/build signals

The target signal is `lang-utf8.out` compared with `lang-utf8.exp` under `make check-lang-utf8`.
