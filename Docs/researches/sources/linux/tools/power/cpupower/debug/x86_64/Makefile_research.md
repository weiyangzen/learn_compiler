# Research: sources/linux/tools/power/cpupower/debug/x86_64/Makefile

## Purpose

This Makefile builds the subset of cpupower debug utilities useful on x86_64 by reusing sources from the i386 debug directory.

## Important APIs and Data Structures

Targets include `centrino-decode`, `powernow-k8-decode`, `all`, `clean`, and `install`, with `OUTPUT`, `DESTDIR`, `bindir`, and `INSTALL` variables.

## Control Flow

Each target compiles the corresponding `../i386/*.c` source into the output directory. `all` builds both, `clean` removes them, and `install` copies them to `bindir`.

## Dependencies

It depends on the i386 debug source files and a C compiler/linker for the host.

## Integration Points

It avoids duplicating source while making selected legacy MSR decoders available in x86_64 debug builds.

## Risks

The reused sources still contain old CPU count and hardware assumptions. Output path handling must match the source-relative compile rules.

## Test and Build Signals

Signals include both binaries compiling from `../i386`, clean removal from `OUTPUT`, and successful installation.
