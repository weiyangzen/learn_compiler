# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/debug-sr.c

## Purpose
This file extends the common debug-register switching logic with nVHE-specific handling for SPE, TRBE/trace filtering, and BRBE so host profiling/trace buffers are safely disabled while a guest runs.

## Important APIs/Data Structures
- Internal helpers include `__debug_save_spe()`, `__debug_restore_spe()`, `__trace_do_switch()`, `__trace_drain_and_disable()`, `__trace_switch_to_guest()`, `__trace_switch_to_host()`, `__debug_save_brbe()`, and `__debug_restore_brbe()`.
- Public nVHE hooks are `__debug_save_host_buffers_nvhe()`, `__debug_switch_to_guest()`, `__debug_restore_host_buffers_nvhe()`, and `__debug_switch_to_host()`.

## Control Flow
- On guest entry, the code conditionally disables host SPE generation, drains and disables TRBE buffers if needed, snapshots/restores `TRFCR_EL1`, and disables BRBE branch recording.
- On guest exit, it restores BRBE, SPE, and trace-buffer state in the reverse order, then delegates architectural debug-register restore to the common helpers.
- The trace path is careful to synchronize before disabling or re-enabling TRBE, including CPU-erratum-specific extra barriers.

## Dependencies
- Builds on `hyp/debug-sr.h` common helpers and uses per-CPU host debug state via `host_data_ptr(...)`.
- Depends on host capability flags such as `HAS_SPE`, `HAS_BRBE`, `TRBE_ENABLED`, and `EL1_TRACING_CONFIGURED`.

## Integration Points
- World-switch code in nVHE paths must call these wrappers around guest entry/exit to avoid host trace/profiling state leaking across the boundary.

## Risks
- Buffer-drain sequencing is subtle and architecture/erratum dependent; mistakes can leave EL2 or guest accesses racing with host trace hardware.
- Protected KVM and non-protected KVM differ in how some host capability flags are interpreted.

## Test/Build Signals
- Runtime behavior is conditioned on host feature flags and CPU capabilities rather than fixed configuration.
- Effective coverage requires host tracing/profiling enabled while guests run, plus CPUs affected by the documented errata.
