# Research: sources/linux/net/strparser/Kconfig

## Purpose

`net/strparser/Kconfig` defines the build symbol for the generic stream parser helper.

## Important APIs and Data Structures

- `config STREAM_PARSER` is a boolean-style internal symbol with `def_bool n`.
- The symbol controls whether `net/strparser/strparser.c` is built through the local Makefile.

## Control Flow

Kconfig evaluates `STREAM_PARSER` as disabled by default. Other Kconfig entries can select or enable it when a subsystem needs the stream parser.

## Dependencies

This file declares no dependencies of its own. Effective dependencies come from whichever subsystem selects `STREAM_PARSER` and from the C file's kernel networking/skbuff/workqueue requirements.

## Integration Points

The symbol is consumed by `net/strparser/Makefile` via `obj-$(CONFIG_STREAM_PARSER)`. Protocol helpers that need framed-message parsing over streams can select it and then call exported `strp_*` APIs.

## Risks

Because the symbol defaults off and has no prompt, missing `select STREAM_PARSER` in a user subsystem will produce unresolved references or missing functionality. Adding a prompt would expose an internal helper as a user choice and could create unsupported build combinations.

## Test and Build Signals

Build signals include `strparser.o` being omitted when `STREAM_PARSER=n` and included when selected. Dependent subsystem builds should fail early if they use `strp_*` APIs without selecting this symbol.
