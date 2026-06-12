# Research: sources/linux/arch/arm64/kvm/hyp/vhe/switch.c

## Purpose
This is the core VHE world-switch implementation. It computes the guest-visible `HCR_EL2` state, loads and unloads vCPU context, activates traps, handles selected exits entirely in hyp mode, runs the guest entry loop, and restores the host on exit or panic.

## Important APIs/Data Structures
- Per-CPU state: `kvm_host_data`, `kvm_hyp_ctxt`, `kvm_hyp_vector`.
- Entry/exit helpers: `kvm_vcpu_load_vhe()`, `kvm_vcpu_put_vhe()`, `__kvm_vcpu_run()`, `__kvm_vcpu_run_vhe()`.
- Trap/config helpers: `__compute_hcr()`, `__activate_traps()`, `__deactivate_traps()`, `fixup_guest_exit()`.
- Fast hyp handlers: `kvm_hyp_handle_timer()`, `kvm_hyp_handle_eret()`, `kvm_hyp_handle_tlbi_el2()`, `kvm_hyp_handle_cpacr_el1()`, `kvm_hyp_handle_zcr_el2()`, `kvm_hyp_handle_sysreg_vhe()`.
- Panic path: `hyp_panic()`, `kvm_unexpected_el2_exception()`.

## Control Flow
- `kvm_vcpu_load_vhe()` records the running vCPU, loads guest sysregs, activates traps, and loads stage-2 state.
- `__kvm_vcpu_run()` masks interrupts appropriately, synchronizes PMR behavior, and delegates to `__kvm_vcpu_run_vhe()`.
- `__kvm_vcpu_run_vhe()` lazily switches FPSIMD, saves host sysregs, activates traps, adjusts the guest PC, restores guest state, enters the guest, and loops on `fixup_guest_exit()` until an exit must be returned.
- `fixup_guest_exit()` normalizes guest-visible PSTATE for nested/VHE-hyp contexts and dispatches ESR-based handlers through `hyp_exit_handlers`.
- Some exits are completed without a full return to the host:
  - timer sysreg reads in guest-hypervisor context,
  - certain `ERET` cases,
  - EL2 TLBI emulation,
  - trapped `CPACR_EL1`,
  - FPSIMD-triggered `ZCR_EL2` preparation.
- On final exit, guest sysregs are saved, traps are deactivated, host sysregs/debug/FPSIMD are restored, and the exit code is returned.

## Dependencies
- Depends on sysreg switch code, stage-2 loading, debug switching, FPSIMD handling, timer helpers, and TLB emulation helpers.
- Uses many ARM64 feature gates such as NV/NV2, E2H/TGE, CNTPOFF, PMR, ptrauth, and speculative-AT workarounds.
- Includes ARM SMCCC/PSCI definitions because guest exits can intersect firmware-call handling elsewhere in the hyp runtime.

## Integration Points
- This is the runtime center of the VHE hyp path and ties together `sysreg-sr.c`, `debug-sr.c`, `timer-sr.c`, `tlb.c`, VGIC code, and generic hyp exit handlers.
- The Makefile gives it a custom warning suppression, suggesting dense initializer tables or architecture macros inside this file.
- Host-side vCPU run code depends on `__kvm_vcpu_run()` as the final EL2 entrypoint.

## Risks
- Guest-visible `HCR_EL2` composition is delicate, especially with nested virtualization and guest-controlled HCR bits.
- Trap activation/deactivation must preserve timer offsets, vector state, and erratum ordering requirements.
- The fast-path exit handlers intentionally bypass full context teardown; any missed state dependency would produce latent corruption.
- Panic handling assumes it can safely deactivate traps and restore host state even from exceptional EL2 conditions.

## Test/Build Signals
- `NOKPROBE_SYMBOL()` marks the critical low-level routines as non-probeable, signaling they are hot and fragile.
- The file relies on explicit barriers (`isb`, `dsb`, `pmr_sync`) and `BUG_ON` assertions as runtime correctness checks.
- Successful linkage of the `hyp_exit_handlers` table and all referenced trap helpers is a strong build-time integration signal.
