# Research: sources/linux/arch/x86/include/asm/mtrr.h

## Purpose
Defines the x86 Memory Type Range Register state model and public API for managing MTRR entries, querying effective memory types, and supporting compat ioctls.

## Important APIs/Data Structures
- `MTRR_CAP_*`, `MTRR_DEF_TYPE_*`, `MTRR_PHYSBASE_*`, and `MTRR_PHYSMASK_*` decode the hardware registers.
- `struct mtrr_state_type` captures the full software shadow of variable and fixed MTRR state.
- `mtrr_bp_init()`, `guest_force_mtrr_state()`, `mtrr_type_lookup()`, `mtrr_add()`, `mtrr_del()`, `mtrr_trim_uncached_memory()`, and `amd_special_default_mtrr()` are the main management/query entry points.
- Compat-user interfaces are declared through `struct mtrr_sentry32`, `struct mtrr_gentry32`, and the `MTRRIOC32_*` ioctl numbers.

## Control Flow
- When `CONFIG_MTRR` is disabled, the management APIs collapse to no-ops or `-ENODEV`, and `mtrr_type_lookup()` reports uncachable as a safe default with `uniform = 1`.
- The indexed helpers and compat ioctls show that callers are expected to both manage live MTRR state and mirror it to userspace-facing interfaces.

## Dependencies
- Depends on `linux/bits.h`, the UAPI MTRR definitions, and optional compat helpers.

## Integration Points
- Shared by legacy MTRR drivers, PAT/memtype code, guest MTRR virtualization, and user APIs that still expose MTRR management on x86.
- The `guest_force_mtrr_state()` helper is a clear integration point with virtualization code.

## Risks
- Memory-type aliasing is a correctness and performance hazard. Any misuse of add/delete semantics or misunderstanding of fixed vs variable ranges can leave inconsistent cache behavior.
- The compat ioctls are layout-sensitive and must preserve legacy user ABI.

## Test/Build Signals
- The dominant build signals are `CONFIG_MTRR` and `CONFIG_COMPAT`.
- The explicit note that some drivers still need this API instead of higher-level write-combining helpers is a signal that the interface remains compatibility-critical.
