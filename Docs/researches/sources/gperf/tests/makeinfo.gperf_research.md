# Research: sources/gperf/tests/makeinfo.gperf

## Purpose

This file is a Texinfo `makeinfo` command table example. It demonstrates that gperf input can target command dispatch rather than language keywords.

## Important APIs/data structures

The visible declaration `COMMAND;` indicates that the real command structure is supplied externally or by surrounding macro context. Each row maps a command token such as `appendix` or `xref` to a handler symbol like `cm_appendix` plus a boolean-like flag.

## Control flow

The file is data-only inside this subset, with no active make target shown in `Makefile.in`. Its intended use is as a gperf input that emits a command lookup table for `makeinfo`-style processing.

## Dependencies

It depends on gperf and on external definitions for the `COMMAND` type alias and the many handler functions referenced in the rows.

## Integration points

Here it primarily serves as an example corpus illustrating non-compiler usage of gperf for command interpreters.

## Risks

Because the type and handler contracts live elsewhere, this fixture can drift out of sync without any local compilation signal. The abbreviated `COMMAND;` declaration also relies on outside context that is not obvious from the file alone.

## Test/build signals

No direct target in the listed makefile consumes it, so only manual generation or external integration can validate it from this subset.
