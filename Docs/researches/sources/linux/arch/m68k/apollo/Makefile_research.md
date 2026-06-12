# Research: sources/linux/arch/m68k/apollo/Makefile

## Purpose
Lists the Apollo platform objects compiled for m68k Apollo support.

## Important APIs/Data Structures
Uses `obj-y := config.o dn_ints.o`.

## Control Flow
No runtime logic exists. Build-time expansion simply compiles the Apollo configuration and interrupt files whenever the directory is selected.

## Dependencies
Depends on `CONFIG_APOLLO` through the parent `arch/m68k/Kbuild`.

## Integration Points
This file is the entry point that pulls the two Apollo platform implementation files into the build.

## Risks
If Apollo support grows but this file is not updated, features silently disappear from builds.

## Test/Build Signals
The signal is straightforward: `config.o` and `dn_ints.o` must appear in Apollo builds.
