# Research: sources/linux/arch/arm64/kvm/hyp/vgic-v3-sr.c

## Purpose
This file manages the virtual GICv3 CPU interface at EL2. It saves and restores list registers and APRs across world switches, activates/deactivates trap mode for the guest CPU interface, reports CPU-interface capabilities, and emulates trapped ICC_* sysreg accesses directly in hyp mode.

## Important APIs/Data Structures
- Save/restore helpers: `__vgic_v3_save_state()`, `__vgic_v3_restore_state()`, `__vgic_v3_save_aprs()`, `__vgic_v3_restore_vmcr_aprs()`, `__vgic_v3_init_lrs()`.
- Trap management: `__vgic_v3_activate_traps()`, `__vgic_v3_deactivate_traps()`, `__vgic_v3_get_gic_config()`.
- Emulation entrypoint: `__vgic_v3_perform_cpuif_access(struct kvm_vcpu *vcpu)`.
- Register access shims: `__gic_v3_get_lr()`, `__gic_v3_set_lr()`, AP0R/AP1R read-write helpers.
- Core state carrier: `struct vgic_v3_cpu_if`, especially `used_lrs`, `vgic_lr[]`, `vgic_vmcr`, `vgic_hcr`, `vgic_ap0r[]`, `vgic_ap1r[]`, and `vgic_sre`.

## Control Flow
- World-switch save path reads active LRs, clears them in hardware, snapshots VMCR/HCR-derived EOIcount, then disables `ICH_HCR_EL2`.
- Restore path re-enables `ICH_HCR_EL2`, reloads used LRs, and applies the ordering barriers needed for MMIO-visible state.
- Trap activation programs `ICC_SRE_EL1`, optionally disables EL1 SRE access, and turns on `ICH_HCR_EL2` trap bits even when no interrupts are injected if sysreg trapping is required.
- CPU interface access emulation decodes the trapped sysreg from ESR, checks nested forwarding rules, picks a read/write helper, mutates VMCR/APR/LR state, and skips the instruction.
- Priority-sensitive operations (`IAR`, `EOIR`, `DIR`, `RPR`, `HPPIR`) reconstruct GIC semantics from LRs and APRs rather than exiting to the host.

## Dependencies
- Depends on GICv3/GICv5 register definitions from `<linux/irqchip/arm-gic-v3.h>`.
- Uses KVM fault/sysreg decode helpers from `<asm/kvm_emulate.h>` and hyp helpers from `<asm/kvm_hyp.h>`.
- Pulls VGIC core definitions from `../../vgic/vgic.h`.
- Uses static branches such as `vgic_v3_has_v2_compat` and `vgic_v3_cpuif_trap`.

## Integration Points
- Built into the VHE hyp image and used during guest entry/exit paths.
- Consumed by world-switch code that needs CPU-interface state save/restore around guest execution.
- Nested virtualization interacts through `__vgic_v3_check_trap_forwarding()`, which decides whether EL2 should emulate locally or forward to a guest hypervisor.
- `vgic-v5-sr.c` extends the save/restore family for newer CPU-interface state, but this file remains the main GICv3 emulation core.

## Risks
- Ordering is fragile: `ICC_SRE_EL1`, `ICH_VMCR_EL2`, and LR state have explicit `isb`/`dsb` requirements.
- Priority emulation is stateful and spread across LRs, APRs, VMCR, and trap bits; any mismatch can break interrupt preemption semantics.
- Nested forwarding policy depends on trap configuration registers and may silently change behavior when NV is enabled.
- Compatibility-mode probing temporarily manipulates SRE state and interrupt masking, which is sensitive to execution context.

## Test/Build Signals
- The file contains several architecture-derived invariants such as `unreachable()` paths and explicit slow-path fallbacks.
- It is part of the VHE object list, so misdeclared symbols or missing helpers surface at build/link time.
- Runtime behavior is strongly signaled through whether the handler returns `1` (emulated), `0` (not handled/forward), or partial handling for `DIR`.
