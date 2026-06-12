# Research: sources/linux/arch/microblaze/kernel/sys_microblaze.c

## Purpose
Provides MicroBlaze-specific syscall wrappers for `mmap` and `mmap2`.

## Important APIs/Data Structures
Defines `SYSCALL_DEFINE6(mmap, ...)` and `SYSCALL_DEFINE6(mmap2, ...)`, both delegating to `ksys_mmap_pgoff()`.

## Control Flow
`mmap` validates that `pgoff` is page-aligned in native units, then converts it from bytes to page units with `pgoff >> PAGE_SHIFT`. `mmap2` validates alignment in 4 KiB units and shifts by `PAGE_SHIFT - 12` before forwarding.

## Dependencies
Depends on the generic mmap syscall implementation and page-size constants.

## Integration Points
These wrappers are referenced from the generated syscall table included by `syscall_table.S`.

## Risks
The only architecture-specific logic is offset validation and conversion, so any page-size mismatch would surface here as bad file-offset interpretation.

## Test/Build Signals
Runtime signal is correct file-backed mmap offset handling for both syscall variants.
