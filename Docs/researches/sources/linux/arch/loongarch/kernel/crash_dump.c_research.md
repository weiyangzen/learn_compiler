# Research: sources/linux/arch/loongarch/kernel/crash_dump.c

## Purpose
Provides the small architecture hook that validates whether a PFN belongs to crash-reserved memory during crash dump handling.

## Important APIs/Data Structures
Key types: `iov_iter`. Key entry points: `memunmap`.

## Control Flow
Main functions in this unit include `memunmap`. Its logic is intentionally tiny: given a PFN, it checks the crash kernel memory reservation boundaries and returns whether the page belongs to the preserved crash image.

## Dependencies
Direct dependencies visible in this file include `linux/crash_dump.h`, `linux/io.h`, `linux/uio.h`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects.

## Test/Build Signals
Useful signals are successful compile/link plus subsystem-specific runtime paths exercising the exported hooks.
