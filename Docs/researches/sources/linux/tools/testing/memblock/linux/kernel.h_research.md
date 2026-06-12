# Research: sources/linux/tools/testing/memblock/linux/kernel.h

## Purpose
Acts as a wrapper kernel header for the memblock user-space simulator.

## Important APIs/data structures
Includes the shared tools kernel header and supporting headers for errno, string routines, printk, linkage, kconfig, Linux string helpers, and ctype.

## Control flow
No control flow beyond the include guard.

## Dependencies
Depends on the relative path `../../include/linux/kernel.h` and other shim or shared tool headers available through the Makefile include paths.

## Integration points
Provides a familiar `<linux/kernel.h>` include target to production memblock code when compiled under `tools/testing/memblock`.

## Risks
Relative include paths are sensitive to directory layout. Missing definitions in included shims surface as simulator build failures.

## Test/build signals
Validated by compiling the memblock simulator; no standalone tests.
