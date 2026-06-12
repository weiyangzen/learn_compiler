# Research: sources/linux/scripts/gdb/Makefile

## Purpose
This Makefile declares the `linux` subdirectory for the kernel GDB helper scripts.

## Important APIs/data structures
- `subdir-y := linux` is the only build directive.

## Control flow
There is no runtime control flow. Kbuild descends into `scripts/gdb/linux`.

## Dependencies
It depends on Kbuild's `subdir-y` handling.

## Integration points
It connects the top-level GDB scripts directory to the Python helper package build/symlink rules in `scripts/gdb/linux/Makefile`.

## Risks
The file is minimal; the primary risk is omitting the subdirectory and therefore not preparing generated/symlinked GDB helpers.

## Test/build signals
The build signal is Kbuild visiting `scripts/gdb/linux` when GDB script support files are prepared.
