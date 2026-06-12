# Research: sources/linux/arch/x86/kernel/cpu/mtrr/mtrr.h

## Purpose
This header defines the internal MTRR subsystem interface shared across the common management layer, generic backend, cleanup logic, proc interface, and legacy vendor backends.

## Important APIs/Data Structures
- Change-mask constants: `MTRR_CHANGE_MASK_FIXED`, `MTRR_CHANGE_MASK_VARIABLE`, `MTRR_CHANGE_MASK_DEFTYPE`.
- `struct mtrr_ops`: backend contract with `set`, `get`, `get_free_region`, `validate_add_page`, and `have_wrcomb`.
- `struct set_mtrr_context`: saved machine state used by lower-level cache-disable sequences.
- External globals: `mtrr_if`, `mtrr_mutex`, `num_var_ranges`, `mtrr_tom2`, `mtrr_state`, `phys_hi_rsvd`, `mtrr_usage_table`.
- Shared helper declarations such as `fill_mtrr_var_range()`, `get_mtrr_state()`, `mtrr_build_map()`, `mtrr_copy_map()`, `generic_rebuild_map()`, and `mtrr_cleanup()`.

## Control Flow
The header has no runtime flow, but it defines the subsystem boundaries. `mtrr.c` owns policy and synchronization, while backend files satisfy `struct mtrr_ops`; `generic.c` and `cleanup.c` share state through the declarations here, and `if.c` uses the same symbols for user-facing access.

## Dependencies
- Includes basic kernel types and assumes architectural MTRR definitions are visible through external includes in users of the header.
- Depends on `struct mtrr_state_type`, `MTRR_MAX_VAR_RANGES`, and `mtrr_type` from the wider x86 MTRR headers.

## Integration Points
- Included by all listed MTRR implementation files.
- Centralizes which functions are generic-only, x86_32-only, or vendor-specific.
- Encodes that `mtrr_enabled()` means “a backend has been selected,” not necessarily that architectural MTRRs exist.

## Risks
- This header is the subsystem ABI surface inside the arch tree; mismatched assumptions about `mtrr_ops` or shared globals can break multiple translation units at once.
- The meaning of `mtrr_enabled()` is intentionally narrow and could be misunderstood by callers expecting a hardware-feature test.

## Test/Build Signals
- Build signal: because every MTRR source file includes this header, signature mismatches are caught early at compile time.
- Configuration signal: `mtrr_set_if()` and `mtrr_register_syscore()` become no-ops on non-32-bit builds, reflecting subsystem partitioning.
