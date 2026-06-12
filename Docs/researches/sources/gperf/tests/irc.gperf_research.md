# Research: sources/gperf/tests/irc.gperf

## Purpose

This file is an IRC command dispatch table example. It demonstrates that gperf can generate a lookup function returning function pointers and arity metadata instead of just tokens.

## Important APIs/data structures

The crucial structure is `struct Message { char *cmd; int (* func)(); int count; int parameters; };`. The prologue declares many external command handlers such as `m_nick`, `m_private`, and `m_ping`, and the rows bind command names to those handlers.

## Control flow

The fixture itself is only a table. No current target in the visible `Makefile.in` consumes it, so it primarily serves as a checked-in example input for gperf users and maintainers.

## Dependencies

It depends on external IRC handler prototypes, gperf's support for function-pointer fields in generated tables, and any external build that chooses to compile the resulting source.

## Integration points

Its integration point is documentary more than automated in this subset: it shows how a protocol command router can be expressed as a gperf input file.

## Risks

Because the handlers are external and untyped beyond old-style `int (*)()`, it would be easy to hide calling-convention or argument-count mismatches until compile or runtime integration elsewhere.

## Test/build signals

There is no direct make target in the listed files, so the available signal is preservation of the fixture itself and any manual gperf smoke use.
