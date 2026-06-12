# Research: sources/linux/tools/thermal/thermal-engine/Makefile

## Purpose
This Makefile builds the `thermal-engine` monitoring tool against the thermal tools support library and libthermal netlink library.

## Important APIs/Data Structures
Important variables are `srctree`, `CFLAGS`, `LDFLAGS`, `VERSION`, and the target `thermal-engine`. The pattern rule compiles a `.c` file into the executable with `-D VERSION`.

## Control Flow
`all` builds `thermal-engine`; the generic `%: %.c` rule invokes the compiler with local and libthermal include paths and links with `-lthermal_tools`, `-lthermal`, `-lconfig`, and libnl libraries. `clean` removes the binary.

## Dependencies
The build depends on `tools/thermal/lib`, `tools/lib/thermal`, libconfig, libnl generic netlink, and kernel tool headers. `srctree` is inferred from the directory layout when not provided.

## Integration Points
This file lets the thermal-engine tool consume `thermal-tools.h` and `thermal.h` while sharing the support library built under `tools/thermal/lib`.

## Risks
The Makefile overwrites rather than appends base `CFLAGS`, so environment-provided flags may be lost. Link order and local library search paths require the dependent libraries to have already been built.

## Test/Build Signals
Successful `make` produces `thermal-engine`. Link failures usually indicate missing `libthermal_tools`, `libthermal`, libconfig, or libnl development files.
