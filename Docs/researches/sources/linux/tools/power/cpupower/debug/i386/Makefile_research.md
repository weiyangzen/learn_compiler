# Research: sources/linux/tools/power/cpupower/debug/i386/Makefile

## Purpose

This Makefile builds legacy i386 cpupower debug utilities for decoding SpeedStep, PowerNow, BIOS GSIC, and PSB data.

## Important APIs and Data Structures

Targets include `centrino-decode`, `dump_psb`, `intel_gsic`, `powernow-k8-decode`, `all`, `clean`, and `install`. It supports `OUTPUT`, `DESTDIR`, `bindir`, and `INSTALL` variables.

## Control Flow

Each binary has a direct single-source compile rule; `intel_gsic` links `-llrmi`. `all` builds all four, `clean` removes them, and `install` copies them into `bindir`.

## Dependencies

It depends on a C compiler, source files in the same directory, and liblrmi for `intel_gsic`.

## Integration Points

These tools are standalone diagnostics outside the main cpupower build, useful for older x86 CPU frequency debugging.

## Risks

The utilities require root or special hardware interfaces at runtime and target old i386-era platforms. Missing liblrmi blocks `intel_gsic`.

## Test and Build Signals

Signals include all four binaries compiling, `clean` removing them from `OUTPUT`, and install placing them under `DESTDIR/usr/bin` by default.
