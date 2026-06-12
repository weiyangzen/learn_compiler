# Research: sources/linux/arch/x86/kernel/cpu/mtrr/amd.c

## Purpose
This file provides the legacy AMD K6-family MTRR backend used on 32-bit systems that do not use the generic Intel-style MTRR architecture. It translates Linux MTRR requests into the K6 `MSR_K6_UWCCR` register format.

## Important APIs/Data Structures
- `amd_get_mtrr()`: decodes one of the two K6 MTRR-like regions from `MSR_K6_UWCCR`.
- `amd_set_mtrr()`: writes a K6 region, handling disable and size-mask encoding.
- `amd_validate_add_page()`: enforces K6 alignment/type constraints.
- `const struct mtrr_ops amd_mtrr_ops`: backend vtable published to the common MTRR layer.

## Control Flow
The common MTRR core selects this backend via `legacy.c` when `X86_FEATURE_K6_MTRR` is present. Subsequent add/delete requests route through `mtrr_if`, which calls `amd_validate_add_page()` before programming `amd_set_mtrr()` under stop-machine synchronization from the generic MTRR core.

## Dependencies
- Depends on `mtrr.h`, `asm/mtrr.h`, `asm/msr.h`, page-shift constants, and generic helpers like `generic_get_free_region()` and `positive_have_wrcomb()`.

## Integration Points
- Consumed through the shared `struct mtrr_ops` interface by `mtrr.c`.
- Selected by `mtrr_set_if()` in `legacy.c` on 32-bit non-generic AMD systems.

## Risks
- The K6 encoding is non-obvious and limited to two regions; mistakes in size inversion or alignment handling would misprogram caching attributes.
- Cache flush ordering is architecture-specific and easy to break if refactored.
- Only UC and WC are supported, so callers expecting broader generic MTRR semantics will fail validation.

## Test/Build Signals
- Build signal: this backend is only built on `CONFIG_X86_32`.
- Runtime signal: invalid requests return `-EINVAL` from `amd_validate_add_page()`.
- Functional signal: the exported `amd_mtrr_ops` advertises only two variable registers and positive WC support.
