# Research: sources/gperf/tests/languages.gperf

## Purpose

This file is a large catalog of ISO 639 and IANA language-tag data used as a realistic high-volume gperf input. It checks generator behavior on thousands of mixed-length codes and multilingual descriptions.

## Important APIs/data structures

The declared payload is `struct language { const char *code; const char *name_en; int num_en; const char *name_fr; int num_fr; };`. Each row carries an identifier plus English and French labels and numeric metadata, which makes it richer than a plain alias map.

## Control flow

`Makefile.in` runs `gperf -C -E -G -I -t` on the file in `check-test`, post-processes the output, and diffs the result against `languages.exp`.

## Dependencies

Dependencies are gperf, the expected output file, and the historical data-generation process documented in the header comments.

## Integration points

It pairs with `charsets.gperf` as a real-world large catalog fixture rather than a compiler-keyword example.

## Risks

The source data is historically dated and includes non-ASCII French spellings. Any data refresh would likely produce a noisy whole-file diff and should be treated as a deliberate corpus update, not a casual cleanup.

## Test/build signals

The live regression signal is `languages.out` versus `languages.exp` in `make check-test`.
