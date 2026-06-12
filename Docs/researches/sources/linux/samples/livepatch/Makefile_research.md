# Research: sources/linux/samples/livepatch/Makefile

## Purpose

Kbuild makefile for the livepatch sample module set.

## Important APIs and Data Structures

Important declarations are seven `obj-$(CONFIG_SAMPLE_LIVEPATCH)` entries for the basic patch, shadow demos, and callback demos.

## Control Flow

Builds all livepatch demo modules under one sample option so they can be combined in documented workflows. Kbuild evaluates the conditional variables during the samples build and emits either kernel objects or userspace binaries.

## Dependencies

Depends on the surrounding Linux kbuild samples infrastructure, relevant Kconfig symbols or user program build support, exported UAPI headers where included, and the toolchain variables supplied by the top-level build.

## Integration Points

Integrates the sample directory with `make samples`, module builds, or userspace sample builds so the adjacent source files are compiled in the intended configuration.

## Risks

Changing object names, config guards, or include flags can silently drop a sample from the build or make it use stale system headers instead of exported kernel headers.

## Test and Build Signals

Build signal is the expected object or binary appearing when the corresponding config/build path is enabled, with no unexpected rebuild warnings or missing-header failures.
