# Research: sources/gperf/tests/test.c

## Purpose

This is the generic line-oriented runtime harness for generated gperf lookup functions that accept normal text keys. It converts stdin lines into membership probes and prints verbose hit/miss traces when requested.

## Important APIs/data structures

The core API assumption is `extern const char * in_word_set (const char *, size_t);`. The harness also defines `MAX_LEN` and uses a `-v` command-line switch convention to enable diagnostics.

## Control flow

`main` reads one line at a time with `fgets`, strips the trailing newline, calls `in_word_set`, and optionally prints either `in word set <key>` or `NOT in word set <key>`.

## Dependencies

It depends on the generated gperf source providing an `in_word_set` symbol compatible with the declared signature, and on standard headers `stdio.h` and `string.h`.

## Integration points

This harness is compiled into `test.$(OBJEXT)` by `Makefile.in` and reused across `check-c`, `check-ada`, `check-modula3`, `check-pascal`, and `check-lang-utf8`.

## Risks

The harness assumes line-oriented, NUL-free text input and a string-returning lookup interface. It is intentionally minimal, so it will not surface payload-field mistakes in struct-returning tables.

## Test/build signals

Its signal comes from the make targets that compile and run it against generated code and then diff the printed transcript.
