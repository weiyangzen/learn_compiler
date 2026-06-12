# Research: sources/linux/arch/x86/kernel/cpu/mtrr/generic.c

## Purpose
This file implements the generic Intel-style MTRR backend and the in-kernel cache-type lookup map derived from fixed and variable MTRRs. It reads/writes MTRR MSRs, reconstructs effective cache-type ranges, supports guest-forced synthetic MTRR state, and provides the generic `mtrr_ops` implementation used on CPUs with architectural MTRRs.

## Important APIs/Data Structures
- `struct cache_map`: normalized cache-type intervals with `start`, `end`, `type`, and fixed-range precedence marker.
- Global MTRR state:
  - `struct mtrr_state_type mtrr_state`
  - `u64 mtrr_tom2`
  - `u32 phys_hi_rsvd`
- Core map and lookup functions:
  - `mtrr_build_map()`
  - `generic_rebuild_map()`
  - `mtrr_copy_map()`
  - `mtrr_type_lookup()`
- Hardware state functions:
  - `get_mtrr_state()`
  - `mtrr_disable()`, `mtrr_enable()`, `mtrr_generic_set_state()`
  - `generic_get_mtrr()`, `generic_set_mtrr()`
  - `fill_mtrr_var_range()`
- Backend vtable: `const struct mtrr_ops generic_mtrr_ops`

## Control Flow
Boot uses `get_mtrr_state()` to snapshot fixed ranges, variable ranges, default type, and AMD TOM2 write-back behavior. `mtrr_build_map()` then composes a normalized memory-type map where fixed ranges are inserted first and marked as dominant, followed by variable MTRRs and any AMD TOM2 synthetic WB interval. After boot, every variable MTRR change made through `mtrr.c` calls `generic_rebuild_map()` so the lookup map stays synchronized.

Lookup users call `mtrr_type_lookup()`, which walks the normalized map and merges overlapping/default types according to architectural precedence. Programming operations use `generic_set_mtrr()` to update one variable range and `mtrr_generic_set_state()` to replay the full saved state when bringing CPUs into alignment.

## Dependencies
- Depends on CPU-feature detection, MSR helpers, memory-type constants, cache/TLB helpers, Hyper-V/confidential-computing hooks, and `mtrr.h`.
- Uses the cleanup layer indirectly through `amd_special_default_mtrr()`.

## Integration Points
- Acts as the default `mtrr_if` on CPUs with `X86_FEATURE_MTRR`, selected by `mtrr_bp_init()` in `mtrr.c`.
- Serves the user-space view in `if.c`, which queries current ranges through `mtrr_if->get()`.
- Supports virtualization use cases via `guest_force_mtrr_state()`, allowing hypervisor-provided or synthetic MTRR layouts to replace hardware reads.

## Risks
- The cache-map normalization logic is central to effective memory typing; subtle overlap/merge bugs affect PAT fallback, MTRR lookups, and sanitizer decisions.
- Guest-forced MTRR state deliberately clears `X86_FEATURE_MTRR`; misusing it can desynchronize software assumptions from hardware capability.
- Reserved-bit handling and mask repair for BIOS-programmed variable ranges are low-level and architecture-sensitive.
- Allocation failure in `mtrr_copy_map()` disables MTRRs in software terms, which is safer than stale lookups but still a major behavior change.

## Test/Build Signals
- Build signal: `generic_mtrr_ops` is the always-built backend used whenever architectural MTRRs exist.
- Runtime signals: `mtrr_debug` boot option enables verbose map/state printing; normal boot logs report map size and composition.
- Consistency signal: `mtrr_state_warn()` reports cross-CPU mismatches discovered during synchronization.
- Verification signal: `mtrr_type_lookup()` and the rebuilt map are the canonical post-programming software model.
