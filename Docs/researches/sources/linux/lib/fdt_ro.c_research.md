# Research: sources/linux/lib/fdt_ro.c

## Purpose

`fdt_ro.c` is a kernel wrapper for the read-only libfdt query implementation.

## Important APIs and Data Structures

The local source defines no APIs itself. It includes the Linux libfdt environment and then `../scripts/dtc/libfdt/fdt_ro.c`, which provides the read-only FDT operations.

## Control Flow

The wrapper has no local branches or functions. Runtime behavior comes entirely from the included libfdt read-only source.

## Dependencies

Dependencies are `linux/libfdt_env.h`, the external `fdt_ro.c` implementation, and build-system support for compiling included C sources in the kernel library.

## Integration Points

This wrapper makes read-only FDT inspection helpers available to kernel devicetree users while sharing the same implementation source as dtc/libfdt.

## Risks

The local file cannot insulate callers from semantic changes in the included implementation. Include-path or environment-header drift can break compilation. Review limited to this file can only verify wrapper wiring.

## Test and Build Signals

The direct build signal is that the included source compiles under Linux. Functional signals come from read-only devicetree lookups, property reads, node traversal, and libfdt validation tests in the broader build.
