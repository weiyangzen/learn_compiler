# Research: sources/linux/include/linux/crash_reserve.h

## Purpose
This header defines crashkernel memory reservation interfaces and constants. It centralizes parsing and reserving memory used by a crash kernel, including optional CMA-backed crash regions.

## Important APIs/data structures
It declares `crashk_res`, `crashk_low_res`, optional `crashk_cma_ranges[]`, and `crashk_cma_cnt`. APIs include `parse_crashkernel()`, `reserve_crashkernel_cma()`, `arch_add_crash_res_to_iomem()`, and `reserve_crashkernel_generic()`. Constants define default low memory size, alignment, and low/high address limits.

## Control flow
Boot code parses the `crashkernel=` command line, determines high/low reservation placement, optionally reserves CMA ranges, and records the crash resources. Architecture code can opt into adding crash resources to iomem.

## Dependencies
It depends on IO resource and range concepts, memory block sizing constants, and init-time allocation context.

## Integration points
The header integrates architecture boot memory setup, memblock, `/proc/iomem` resource publication, kexec crash loading, and optional DMA/CMA allocation for crash kernels.

## Risks
Crash memory must be aligned and must not collide with normal allocations. High/low split errors can make the crash kernel unbootable on devices needing low memory. Stubbed generic reservation on unsupported builds means callers must avoid assuming a reservation exists.

## Test/build signals
Build coverage includes kexec/crashkernel reservation and `CONFIG_CRASH_RESERVE`. Runtime signals include parsed boot parameter results, reserved resources in iomem, and successful crash kernel loading with high/low memory constraints.
