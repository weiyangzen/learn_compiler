# Research: sources/linux/arch/arm64/kvm/vgic/vgic-v3-nested.c

## Purpose
This file implements nested VGICv3 handling for L2 guests. It bridges the gap between L1’s virtual EL2-visible GIC state, the real hardware LRs/APRs used by L0, and maintenance-interrupt handoff between L2 and L1.

## Important APIs/data structures
The main data structures are:
- `struct mi_state`, which models computed maintenance-interrupt status
- `struct shadow_if`, a per-CPU shadow VGIC state used while an L2 guest runs

Key APIs include:
- Nested-state detection: `vgic_state_is_nested()`
- Status register synthesis: `vgic_v3_get_eisr()`, `vgic_v3_get_elrsr()`, `vgic_v3_get_misr()`
- Run-loop hooks: `vgic_v3_load_nested()`, `vgic_v3_put_nested()`, `vgic_v3_flush_nested()`, `vgic_v3_sync_nested()`
- Maintenance IRQ handling: `vgic_v3_handle_nested_maint_irq()`, `vgic_v3_nested_update_mi()`

## Control flow
Nested operation uses a shadow-copy model:
1. On nested load, `vgic_v3_create_shadow_state()` copies L1’s VNCR-backed VGIC state into per-CPU shadow storage and rewrites HW-backed LR physical IDs when needed.
2. The shadow state is pushed into the actual hardware interface so L2 can run with native LR execution.
3. On nested exit, `vgic_v3_sync_nested()` copies LR state back into L1-visible sysregs, emulates hardware deactivation effects, syncs VMCR/HCR fields, and regenerates the L1 maintenance interrupt level.
4. `vgic_v3_handle_nested_maint_irq()` forwards a pending hardware MI to L1 as a virtual interrupt and disables the live hardware interface.

## Dependencies
This file depends on generic VGICv3 LR/deactivation logic from `vgic-v3.c`, KVM nested virtualization state helpers from `asm/kvm_nested.h`, sysreg accessor helpers, and `vgic.h` interrupt injection helpers.

## Integration points
`vgic-v3.c` calls `vgic_v3_load_nested()` and `vgic_v3_put_nested()` instead of the normal load/put path when nested state is active. Trapped system-register emulation can query `vgic_v3_get_eisr()`, `vgic_v3_get_elrsr()`, and `vgic_v3_get_misr()` to emulate EL2-visible status registers for L1.

## Risks
This code is inherently subtle because L0 does not directly observe many L1-managed VGIC register changes while L2 runs. The shadow interface intentionally duplicates state to preserve behavior, but stale mappings, incorrect HW-bit translation, or mistimed MI regeneration would break nested interrupt delivery. The comments explicitly note quality limits in MI emulation because many registers are VNCR-backed instead of trapped.

## Test/build signals
Build signals are linkage into the VGICv3 backend and availability of nested virtualization support. Runtime signals are nested guest entry/exit with correct LR propagation, maintenance interrupt forwarding, and preservation of L1-visible sysreg state. There are no standalone nested-VGIC tests in this file.
