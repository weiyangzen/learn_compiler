# Research: sources/linux/net/strparser/Makefile

## Purpose

`net/strparser/Makefile` connects the stream parser implementation to Kbuild.

## Important APIs and Data Structures

- `obj-$(CONFIG_STREAM_PARSER) += strparser.o` builds the stream parser object when the Kconfig symbol is enabled.

## Control Flow

There is no runtime control flow. Kbuild includes or excludes `strparser.o` based on `CONFIG_STREAM_PARSER`.

## Dependencies

The Makefile depends on the `STREAM_PARSER` symbol declared in the same directory's Kconfig file.

## Integration Points

Networking subsystems that select `STREAM_PARSER` receive the exported functions implemented in `strparser.c` as part of the kernel or module link.

## Risks

The Makefile is intentionally minimal. The main risk is build linkage: if source files are added to the stream parser helper but not listed here, they will not build; if `strparser.o` is renamed without updating this line, selected configurations will fail.

## Test and Build Signals

Build validation is simply checking that `CONFIG_STREAM_PARSER=y/m` compiles and links `strparser.o`, while disabled configurations do not include it.
