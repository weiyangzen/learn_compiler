# Research: sources/linux/lib/fdt_sw.c

## Purpose

`fdt_sw.c` is a Linux wrapper for libfdt sequential-write routines.

## Important APIs and Data Structures

The wrapper has no local declarations beyond includes. It imports `linux/libfdt_env.h` and then `../scripts/dtc/libfdt/fdt_sw.c`, which contains the actual sequential-write implementation.

## Control Flow

There is no local function body or branch. The external included file supplies runtime behavior.

## Dependencies

Dependencies are the Linux libfdt environment header, the relative `scripts/dtc/libfdt/fdt_sw.c` source, and kernel build support for this include style.

## Integration Points

Kernel code that constructs FDT blobs in sequential-write mode receives the implementation through this wrapper object.

## Risks

The wrapper cannot expose or validate state-machine requirements for sequential writes; those live in the included source. Compile-time or semantic changes in the external libfdt source directly affect this object.

## Test and Build Signals

Signals include successful compilation plus tests that begin an FDT, add nodes and properties in sequential order, finish the blob, and validate it with read-only libfdt operations.
