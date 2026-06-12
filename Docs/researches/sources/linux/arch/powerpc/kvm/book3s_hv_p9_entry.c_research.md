# Research: sources/linux/arch/powerpc/kvm/book3s_hv_p9_entry.c

## Purpose
This file is the POWER9-era host/guest transition engine for Book3S HV. It loads guest SPR/FP/VMX/TM state, switches MMU context between host and guest, coordinates TLB flush requirements, enters the guest, decodes exit reasons, restores host state, and records timing and per-vCPU architectural state on return.

## Important APIs/Data Structures
- `kvmhv_vcpu_entry_p9()`: the main POWER9 guest entry/exit routine.
- `load_vcpu_state()` / `store_vcpu_state()`: bring guest SPR/TM/FP/vector state into hardware and save it back out.
- `save_p9_host_os_sprs()` / `restore_p9_host_os_sprs()`: preserve host IAMR/AMR and other OS-managed SPRs across guest execution.
- `switch_mmu_to_guest_radix()`, `switch_mmu_to_guest_hpt()`, `switch_mmu_to_host()`: low-level MMU-context switch helpers.
- `save_clear_host_mmu()` / `save_clear_guest_mmu()`: clean up host or guest SLB state depending on radix-vs-hash mode.
- `check_need_tlb_flush()` and `flush_guest_tlb()`: per-core/per-thread logic for deferred guest TLB invalidations.
- `kvmppc_msr_hard_disable_set_facilities()`: hard-disables interrupts and ensures required facilities such as FP/VSX/TM are enabled before guest entry.
- `struct p9_host_os_sprs` and `struct kvmhv_tb_accumulator`: temporary host SPR snapshots and optional timing accumulators.

## Control Flow
- `kvmhv_vcpu_entry_p9()` begins by computing HDEC time remaining, snapshotting host SPRs and host PMU-related values, and saving host IAMR/AMR state.
- It hard-disables interrupts while ensuring mandatory facility bits are present in MSR, aborting early if a lazy interrupt is already pending.
- Guest architectural state is loaded with `load_vcpu_state()`. If a guest TB offset is configured, the host timebase is adjusted into guest-relative space before entry.
- The function programs shared performance/time state (`VTB`, `PURR`, `SPURR`, `PCR`, `DPDES`), debug/watchpoint registers, TM/PSSCR state, HFSCR, guest HSRR0/1, and guest SPRGs.
- It marks `local_paca->kvm_hstate.in_guest`, optionally disables MMU for unsafe combinations, clears/saves host MMU state, switches to guest MMU context, performs any pending TLB flush, loads HDEC/DEC, and finally jumps into real guest execution via `kvmppc_p9_enter_guest()`.
- On exit it saves SRR/DAR/DSISR first, derives the exit trap, restores GPRs from PACA save areas, and then dispatches trap-specific handling for machine checks, HMIs, emulation assists, HDSI/HISI, facility-unavailable, and TM softpatch cases.
- It updates consumed PURR/SPURR, VTB, PID, PSSCR, SPRGs, doorbell state, and decrementer expiry, then subtracts any applied TB offset and switches MMU state back to host.
- After host MMU is live again it reenables MSR facilities, stores guest state with `store_vcpu_state()`, restores host PMU/debug/HFSCR state, rearms host decrementer handling, restores host OS SPRs, clears `in_guest`, and issues copy-paste abort on new-enough CPUs.

## Dependencies
- POWER9-specific Book3S HV runtime support from `book3s_hv.h`, PMU helpers, TM helpers, machine-check/HMI helpers, and low-level assembly entry code.
- CPU feature gates such as `CPU_FTR_TM`, `CPU_FTR_P9_TM_HV_ASSIST`, `CPU_FTR_P9_RADIX_PREFETCH_BUG`, `CPU_FTR_DAWR1`, and `CPU_FTR_ARCH_31`.
- PACA and per-vcore KVM state (`local_paca->kvm_hstate`, `struct kvmppc_vcore`).
- FP/vector state save-restore helpers and PMU switching code.

## Integration Points
- This is the core runtime engine used by Book3S HV run loops on POWER9-class processors.
- It integrates directly with nested execution via `vcpu->arch.nested`, nested shadow LPIDs, and nested TLB flush masks.
- Trap-specific follow-on handlers come from neighboring files: TM emulation, RAS/HMI handling, PMU switching, and assembly guest-entry code.
- Its TLB flush and MMU-switch behavior depends on state prepared by MMU invalidation code and by VM-wide `need_tlb_flush` masks.

## Risks
- This file is the highest-consequence state transition path in the subsystem. Any missing host or guest SPR save/restore can corrupt either side across entry/exit.
- Ordering requirements are strict: MMU switch, `in_guest`, RI handling, TB adjustment, and PMU/TM state transitions all depend on exact sequencing.
- The path contains hardware-specific bug workarounds for multiple POWER9 errata. Removing or reordering them can create failures that only appear on specific steppings.
- Nested guests, TM-assist, and HMI/machine-check exits all create specialized control flow branches that are easy to regress during cleanup.
- TLB flush logic is shared per core while bookkeeping is per thread; races are tolerated in some places but only under carefully chosen semantics.

## Test/Build Signals
- Compile-time signal: POWER9 Book3S HV build with optional timing/TM support.
- Runtime signal: guest entry should succeed only when host feature probes and MMU mode expectations line up; otherwise the run path returns specific trap reasons early.
- Functional signal: regressions show up as bad guest entry/exit state, wrong decrementer behavior, broken nested runs, PMU leakage, or TM/HMI mishandling.
- Maintenance signal: any change to guest SPR fields, PACA save areas, or low-level assembly entry/exit conventions requires cross-checking this file and the assembly handler file together.
