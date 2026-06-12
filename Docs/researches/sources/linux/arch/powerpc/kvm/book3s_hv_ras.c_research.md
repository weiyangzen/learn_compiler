# Research: sources/linux/arch/powerpc/kvm/book3s_hv_ras.c

## Purpose
This file implements reliability/availability/serviceability handling for Book3S HV guests in real mode. It handles guest machine checks, POWER9 HMI entry, and pre-POWER9 subcore/timebase resynchronization so severe hardware events can be survived or forwarded correctly during guest execution.

## Important APIs/Data Structures
- `kvmppc_realmode_machine_check()`: captures a real-mode guest machine check, performs limited recovery when possible, and records the machine-check event in the vCPU.
- `kvmppc_realmode_mc_power7()`: POWER7-specific recovery logic for SLB/DERAT/TLB multi-hit and parity cases.
- `reload_slb()`: restores guest SLB shadow contents after SLB-related machine-check conditions.
- `kvmppc_p9_realmode_hmi_handler()`: POWER9 HMI handler that normalizes timebase offset state around early HMI processing.
- `kvmppc_realmode_hmi_handler()`: pre-POWER9 subcore-aware HMI coordination path, including TB resync.
- `kvmppc_subcore_enter_guest()` / `kvmppc_subcore_exit_guest()`: maintain per-subcore in-guest state used during HMI coordination.
- `local_paca->sibling_subcore_state`: shared per-core state used for TB resync leader election and guest-exit synchronization.

## Control Flow
- For machine checks, `kvmppc_realmode_machine_check()` either lets FWNMI guests handle recovery themselves or uses `kvmppc_realmode_mc_power7()` to repair recoverable SLB/TLB conditions in place.
- It then fetches the machine-check event record with `get_mce_event()` and stores it in `vcpu->arch.mce_evt` so virtual-mode code can finish handling later.
- On POWER9, `kvmppc_p9_realmode_hmi_handler()` first removes any applied guest TB offset, runs HMI/debug-trigger handling, then reapplies the guest TB offset if the guest will continue.
- On pre-POWER9 systems, `kvmppc_realmode_hmi_handler()` coordinates all subcores on the core: mark self out of guest, wait for sibling subcores, invoke early HMI handling, elect one thread to call `opal_resync_timebase()`, and release the others once TB resync finishes.
- The subcore helper functions maintain the shared `in_guest[]` array so only safe points trigger core-wide timebase resynchronization.

## Dependencies
- OPAL/HMI/MCE platform interfaces: `opal_resync_timebase()`, `ppc_md.hmi_exception_early`, `get_mce_event()`, `hmi_handle_debugtrig()`.
- PACA and sibling-subcore state, split-core mode metadata, and thread/core topology helpers.
- Guest SLB shadow registration and low-level TB SPR accessors.

## Integration Points
- Invoked from real-mode exit paths in the assembly and POWER9 entry code when a guest takes machine check or HMI.
- Its TB offset handling must match the entry code’s `tb_offset_applied` semantics exactly.
- Machine-check event storage feeds later virtual-mode handling outside this file.

## Risks
- HMI/TB resync is global to a core, not a thread. Incorrect coordination can corrupt timebase state for sibling subcores.
- Recovery paths are architecture-specific and intentionally partial; new machine-check/HMI causes may bypass the assumptions here.
- The file manipulates live TB offset state in the middle of exit handling, so ordering mistakes can double-apply or lose offsets.
- FWNMI guests bypass the local recovery path and therefore depend on external firmware behavior.

## Test/Build Signals
- Compile-time signal: Book3S HV on Power systems with machine-check/HMI support.
- Functional signal: recoverable SLB/TLB machine checks should not immediately kill the guest, and HMI should preserve correct timebase accounting across exit.
- Regression signal: wrong TB handling shows up as guest clock jumps after HMI; wrong machine-check handling shows up as repeated traps or lost event records.
