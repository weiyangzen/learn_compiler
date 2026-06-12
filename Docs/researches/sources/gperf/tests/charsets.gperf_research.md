# Research: sources/gperf/tests/charsets.gperf

## Purpose

This file is a generated alias table for IANA character-set names and numeric MIBenum values. It is meant to stress large generated datasets with aliases, negative alias markers, and many near-colliding names.

## Important APIs/data structures

The central structure is `struct charset { const char *name; int mib; };`, where positive values identify canonical names and negative values encode aliases. The leading comments also document the intended gperf options, including a custom hash function name `charset_hash` and entry function `charset_entry`.

## Control flow

The body is pure data. `Makefile.in` runs `gperf -C -E -G -I -t` on it during `check-test`, post-processes the generated C source, and diffs the result against `charsets.exp`.

## Dependencies

It depends on gperf, the original `charsets.awk` generation convention noted in the header, and external expectations that canonical-versus-alias sign encoding remains unchanged.

## Integration points

This fixture sits in the same role as `languages.gperf`: a large real-world catalog used to catch performance and emitter regressions that do not show up on toy keyword lists.

## Risks

The catalog is explicitly dated to 2002. Staleness is acceptable for a regression corpus, but refreshing it would likely rewrite the entire generated output and expected file. The negative-value alias convention is also easy to misunderstand.

## Test/build signals

The concrete build signal is `charsets.out` versus `charsets.exp` inside `make check-test`.
