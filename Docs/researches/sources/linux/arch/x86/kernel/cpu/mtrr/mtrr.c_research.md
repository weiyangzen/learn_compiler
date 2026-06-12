# Research: sources/linux/arch/x86/kernel/cpu/mtrr/mtrr.c

## Purpose
This file is the top-level MTRR management layer. It exposes public add/delete helpers, synchronizes MTRR updates across CPUs, performs boot-time backend selection and initialization, manages usage counts, and provides the WC fallback API used by drivers when PAT is unavailable.

## Important APIs/Data Structures
- Global control:
  - `u32 num_var_ranges`
  - `unsigned int mtrr_usage_table[]`
  - `DEFINE_MUTEX(mtrr_mutex)`
  - `const struct mtrr_ops *mtrr_if`
- Public APIs:
  - `mtrr_add_page()`, `mtrr_add()`
  - `mtrr_del_page()`, `mtrr_del()`
  - `arch_phys_wc_add()`, `arch_phys_wc_del()`, `arch_phys_wc_index()`
  - `mtrr_bp_init()`, `mtrr_save_state()`
- Synchronization:
  - `set_mtrr()`
  - `mtrr_rendezvous_handler()`
- Boot/finalization:
  - `mtrr_bp_init()`
  - `mtrr_init_finalize()`

## Control Flow
During boot, `mtrr_bp_init()` selects either the generic backend or a legacy backend, determines the variable-range count, initializes usage tracking, optionally reads and sanitizes the hardware state, and builds the cache-type map. After the rest of the subsystem comes up, `mtrr_init_finalize()` copies the init-time map to dynamic memory, emits mismatch warnings, and registers syscore state for legacy backends when needed.

At runtime, add/delete requests first validate alignment/type support through the active backend, then serialize with `cpus_read_lock()` and `mtrr_mutex`. Actual hardware updates happen through `set_mtrr()`, which uses `stop_machine_cpuslocked()` so every online CPU executes the backend `set()` callback in a safe, synchronized state. After each successful update, the generic backend rebuilds its software cache map.

## Dependencies
- Depends on `mtrr.h`, CPU feature and PCI helpers, stop-machine infrastructure, PAT state, syscore, and the selected backend’s `struct mtrr_ops`.
- Collaborates closely with `generic.c`, `cleanup.c`, `legacy.c`, and `if.c`.

## Integration Points
- Front-door API for kernel drivers requesting WC mappings when PAT is missing.
- Calls into backend `mtrr_if` methods chosen by `mtrr_bp_init()`.
- Uses `mtrr_cleanup()` and `mtrr_build_map()` to reconcile firmware state and expose lookup-ready cache typing.

## Risks
- Stop-machine-based updates are heavyweight but necessary; breaking this synchronization risks inconsistent per-CPU cache policies.
- Overlap/type-compatibility logic in `mtrr_add_page()` is subtle and user-visible.
- Usage-count mistakes can leak active MTRRs or prematurely disable live regions.
- Boot-time fallback behavior differs between generic and legacy backends, so backend selection errors have large downstream impact.

## Test/Build Signals
- Build signal: `subsys_initcall(mtrr_init_finalize)` completes subsystem setup after early boot.
- Runtime signals: warnings cover invalid sizes, unsupported WC, overlap/type mismatch, lack of free MTRRs, and disabled MTRR scenarios.
- Functional signal: `arch_phys_wc_add()` exposes whether PAT bypassed the MTRR path or a real MTRR handle was allocated.
