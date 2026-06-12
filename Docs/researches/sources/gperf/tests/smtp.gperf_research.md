# Research: sources/gperf/tests/smtp.gperf

## Purpose

This file is a self-contained case-insensitive SMTP header lookup example. Unlike many fixtures, it carries both the gperf table input and the runtime verification program in one file.

## Important APIs/data structures

The data structure is `struct header_state { const char *field_name; };`. The generated API is expected to be `header_entry`, and the trailer provides helper `my_case_strcmp` plus a `main` that walks the generated `wordlist` and probes both original-case and toggled-case variants.

## Control flow

`Makefile.in` exercises the file three times in `check-smtp`: default `--ignore-case`, `--compare-strncmp`, and `--compare-lengths`. Each generated `smtp.c` is compiled and executed, with failures reported by the embedded `main` rather than by a text diff.

## Dependencies

Dependencies include gperf, the system C toolchain, standard headers `string.h`, `stdio.h`, `stdlib.h`, and `ctype.h`, and the generated symbols `wordlist`, `header_entry`, `MAX_HASH_VALUE`, and `MAX_WORD_LENGTH`.

## Integration points

This is the dedicated runtime-validation fixture for case-insensitive lookup behavior inside the gperf test suite.

## Risks

The custom case folding is ASCII-only, which is fine for SMTP headers but worth remembering if the example is repurposed. It also depends on generated symbol names remaining stable across option variants.

## Test/build signals

The signal is process exit status from the compiled `smtp` executable in all three `check-smtp` variants.
