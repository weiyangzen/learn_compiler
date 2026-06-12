# Research: sources/linux/lib/fdt_rw.c

## Purpose

`fdt_rw.c` is a Linux wrapper for libfdt routines that modify flattened devicetree blobs.

## Important APIs and Data Structures

The wrapper defines no local APIs or data structures. It includes `linux/libfdt_env.h` and then the external `../scripts/dtc/libfdt/fdt_rw.c` implementation.

## Control Flow

No local control flow exists. All runtime paths are imported from the included libfdt read-write source.

## Dependencies

The file depends on the Linux libfdt environment and the relative external `fdt_rw.c`. It assumes the included implementation can be compiled as part of the kernel library object set.

## Integration Points

Kernel code that edits FDT blobs links the implementation through this wrapper, keeping the source shared with dtc/libfdt.

## Risks

Mutation semantics, bounds checks, and error handling are not visible in the wrapper and must be validated in the included source or tests. Textual inclusion means build errors may be attributed to the wrapper path even for external code.

## Test and Build Signals

Signals include clean compilation and tests that add, resize, delete, or update FDT nodes/properties and then validate the resulting blob through libfdt checks.
