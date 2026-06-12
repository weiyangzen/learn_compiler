# Research: sources/linux/samples/damon/Makefile

## Purpose

Kbuild makefile for the DAMON sample modules.

## Important APIs and Data Structures

Important declarations are three `obj-$(CONFIG_SAMPLE_DAMON_*)` entries for `wsse.o`, `prcl.o`, and `mtier.o`.

## Control Flow

Maps each DAMON sample Kconfig option to its module object. Kbuild evaluates the conditional variables during the samples build and emits either kernel objects or userspace binaries.

## Dependencies

Depends on the surrounding Linux kbuild samples infrastructure, relevant Kconfig symbols or user program build support, exported UAPI headers where included, and the toolchain variables supplied by the top-level build.

## Integration Points

Integrates the sample directory with `make samples`, module builds, or userspace sample builds so the adjacent source files are compiled in the intended configuration.

## Risks

Changing object names, config guards, or include flags can silently drop a sample from the build or make it use stale system headers instead of exported kernel headers.

## Test and Build Signals

Build signal is the expected object or binary appearing when the corresponding config/build path is enabled, with no unexpected rebuild warnings or missing-header failures.
