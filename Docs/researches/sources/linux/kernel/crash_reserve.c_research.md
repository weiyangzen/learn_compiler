# Research: sources/linux/kernel/crash_reserve.c

## Purpose
This file parses `crashkernel=` boot parameters and reserves physical memory for the crash kernel, including optional low-memory and CMA reservations. It owns the generic `crashk_res` and `crashk_low_res` resources used by crash/kexec code.

## Important APIs and Data Structures
- `crashk_res` and `crashk_low_res` are `struct resource` descriptors for reserved crash-kernel memory.
- `parse_crashkernel()` is the architecture-facing command-line parser for simple, range-based, high/low, and CMA forms.
- Internal parsers handle `crashkernel=size[@offset]`, `ramsize-range:size[,..][@offset]`, and suffix forms `,high`, `,low`, and `,cma`.
- `reserve_crashkernel_generic()` allocates crash memory with memblock and records resources.
- `reserve_crashkernel_cma()` reserves one or more CMA ranges when `CRASHKERNEL_CMA` is available.
- `insert_crashkernel_resources()` inserts resources later when the architecture does not do early insertion.

## Control Flow
Parsing first finds the last applicable `crashkernel=` occurrence, skipping suffix variants for normal parsing. If generic reservation supports high/low forms and no normal setting exists, it parses `,high`, then optional `,low`, defaulting low memory if omitted. Optional `,cma` is parsed independently when requested by the caller.

Reservation chooses a fixed base if specified, otherwise low memory by default or high memory for `,high`. If low allocation fails for the simple form, it falls back to high memory and requests default low memory. If high allocation fails for `,high`, it can fall back to low. Successful reservations are recorded, kmemleak is told to ignore them, and resources are inserted either early or via `early_initcall()`.

## Dependencies
The code depends on memblock allocation/free, kernel resource insertion, architecture constants such as crash address limits and alignment, CMA APIs, kmemleak, command-line early parameter registration, and kexec/crash internal headers.

## Integration Points
Architecture boot code calls `parse_crashkernel()` and reservation helpers. `crash_core.c` later uses `crashk_res`, `crashk_low_res`, and `crashk_cma_ranges` for crash image sizing, shrinking, and crash-kernel DMA delay decisions. The dummy `early_param("crashkernel", ...)` marks the parameter as recognized even when architecture code performs the real parsing.

## Risks
Command-line parsing is sensitive to suffix selection and "last option wins" behavior. Memory size rounding in range parsing intentionally compensates for firmware reservations but can surprise boundary cases. Failed low-memory reservation after high allocation frees the high block, so callers must handle missing crash kernels. CMA reservation may reserve less than requested in multiple ranges, which must be reflected accurately to later crash paths.

## Test and Build Signals
Build paths depend on `CONFIG_ARCH_HAS_GENERIC_CRASHKERNEL_RESERVATION`, `CONFIG_64BIT`, `CRASHKERNEL_CMA`, and `HAVE_ARCH_ADD_CRASH_RES_TO_IOMEM_EARLY`. Runtime validation includes booting with simple, ranged, fixed-offset, high/low, and CMA `crashkernel=` strings and checking dmesg plus `/proc/iomem` resource entries.
