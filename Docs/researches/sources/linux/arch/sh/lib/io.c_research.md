# Research: sources/linux/arch/sh/lib/io.c

## Purpose
- Implements raw string I/O accessors for SH, providing loop-based read/write helpers for port or MMIO ranges.

## Important APIs/Data Structures
- Key exported APIs are `__raw_readsl` and `__raw_writesl`.
- Locally defined functions include Copyright, __raw_writesl.

## Control Flow
- The routines iterate over the requested count, perform the architecture-specific raw read/write primitive for each element, and advance the buffer pointer.

## Dependencies
- Includes architecture and kernel interfaces: linux/module.h, linux/io.h.
- Depends on low-level SH I/O access macros and generic callers in drivers or subsystem glue.

## Integration Points
- Exports symbols for other SH or generic kernel code: EXPORT_SYMBOL(__raw_readsl);; EXPORT_SYMBOL(__raw_writesl);.
- Exports architecture I/O helpers used by driver code that needs repeated 32-bit transfers.

## Risks
- Width/count mistakes or ordering issues can corrupt device transfers silently.

## Test/Build Signals
- File size is 79 lines, which is a rough signal of maintenance complexity and review surface.
- The `EXPORT_SYMBOL` lines are the main build signal; meaningful validation requires device-driver I/O exercising read/write string paths.
