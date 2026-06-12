# Research: sources/linux/mm/failslab.c

## Purpose

`failslab.c` implements slab allocator fault injection. It lets tests force selected slab allocations to fail according to common fault-injection policy while respecting slab-specific filters such as bootstrap cache exclusion and optional cache opt-in.

## Important APIs/Data Structures

- The static `failslab` object contains a `fault_attr`, an `ignore_gfp_reclaim` filter, and a `cache_filter` toggle.
- `should_failslab()` is the allocator-facing decision function and returns `-ENOMEM` when an allocation should fail.
- `setup_failslab()` parses the `failslab=` boot parameter.
- `ALLOW_ERROR_INJECTION(should_failslab, ERRNO)` allows error-injection tooling to force errno-style returns.
- `failslab_debugfs_init()` exposes debugfs controls when configured.

## Control Flow

`should_failslab()` excludes the bootstrap `kmem_cache`, `__GFP_NOFAIL` allocations, optional direct-reclaim allocations, and caches that have not opted in with `SLAB_FAILSLAB` when `cache_filter` is enabled. It propagates `FAULT_NOWARN` when `__GFP_NOWARN` is set, then calls `should_fail_ex()` with the cache object size as the failure-size signal. A true decision returns `-ENOMEM`; otherwise it returns zero.

Boot-time setup fills the shared fault attribute from the `failslab=` parameter. Late debugfs initialization creates the `failslab` attribute directory and booleans for `ignore-gfp-wait` and `cache-filter`.

## Dependencies

The file depends on the fault-injection framework, slab internals from `slab.h`, debugfs, error-injection metadata, GFP flags, cache flags, and late initcall infrastructure.

## Integration Points

Slab allocation paths call `should_failslab()` to decide whether to simulate failure. Tests control behavior through boot parameters, debugfs, and error-injection tooling. The optional `SLAB_FAILSLAB` filter lets particular caches participate in injection while others are protected.

## Risks

The bootstrap cache must never be failed because allocator setup depends on it. `__GFP_NOFAIL` is protected to preserve allocator contracts. Enabling broad slab fault injection can destabilize unrelated subsystems, so `ignore_gfp_reclaim` defaults to true and cache filtering can narrow scope. `__GFP_NOWARN` is honored to avoid logging paths that may be unsafe or noisy during intentional injection.

## Test/Build Signals

With `CONFIG_FAULT_INJECTION_DEBUG_FS`, debugfs should expose the `failslab` knobs. Runtime signal is controlled `-ENOMEM` from slab allocation paths under configured policies. Boot parameter parsing through `failslab=` is the early configuration path.
