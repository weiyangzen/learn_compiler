# Research: sources/linux/tools/include/nolibc/inttypes.h

## Purpose

`inttypes.h` is a placeholder shim for nolibc's minimal integer type environment.

## Important APIs and Data Structures

This file does not define format macros or conversion functions itself. It includes `nolibc.h`, which brings in `stdint.h`, `stdio.h`, and the rest of the nolibc umbrella.

## Control Flow

There is no runtime flow. Including this header only expands the nolibc include graph.

## Dependencies

The sole dependency is `nolibc.h`.

## Integration Points

It lets source code that includes `<inttypes.h>` continue to compile in nolibc-oriented builds when it only needs the types already provided elsewhere.

## Risks

Programs that require standard `PRI*`, `SCN*`, `imaxdiv()`, or `strtoimax()` interfaces may fail because this shim is intentionally minimal.

## Test and Build Signals

Signals include direct inclusion builds and compile tests that confirm basic integer types are available while unsupported inttypes-specific macros are not accidentally promised.
