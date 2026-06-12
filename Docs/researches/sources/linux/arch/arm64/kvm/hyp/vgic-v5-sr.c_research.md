# Research: sources/linux/arch/arm64/kvm/hyp/vgic-v5-sr.c

## Purpose
This file adds GICv5-specific save/restore support for extra CPU-interface state, especially APR, VMCR, ICSR, and private interrupt (PPI) state including DVI-managed state and priority registers.

## Important APIs/Data Structures
- `__vgic_v5_save_apr()`
- `__vgic_v5_restore_vmcr_apr()`
- `__vgic_v5_save_ppi_state()`
- `__vgic_v5_restore_ppi_state()`
- `__vgic_v5_save_state()`
- `__vgic_v5_restore_state()`
- Main state carrier: `struct vgic_v5_cpu_if`.

## Control Flow
- Save helpers snapshot APR, VMCR/ICSR, active/pending PPI bitmaps, and all architected priority registers.
- PPI save disables DVI at the end by zeroing `SYS_ICH_PPI_DVIR{0,1}_EL2`.
- Restore first disables compatibility mode V3 behavior, restores VMCR/APR, then reconstructs PPI active/enabled/pending state and priority registers.
- Pending restoration is filtered with `bitmap_andnot()` so only non-DVI PPIs are written back to `PENDR`.
- When only 64 PPIs are supported, the upper-bank registers are explicitly zeroed.

## Dependencies
- Uses GICv5 register definitions from `<linux/irqchip/arm-gic-v5.h>`.
- Uses hyp sysreg helpers from `<asm/kvm_hyp.h>`.
- Depends on bitmap helpers and `host_data_ptr(vgic_v5_ppi_state)` storage established elsewhere in the hyp runtime.

## Integration Points
- Built from the VHE hyp Makefile and linked alongside `vgic-v3-sr.o`.
- Complements the older v3 save/restore path by handling CPU-interface state that only exists on GICv5-capable systems.
- World-switch code can call these helpers when the CPU interface reports v5 support.

## Risks
- The implementation assumes `VGIC_V5_NR_PRIVATE_IRQS` is either 64 or 128 bits wide; the code enforces only the 64-bit divisibility invariant.
- DVI ordering matters because guest-owned interrupt configuration must override host-captured state in the right sequence.
- The explicit upper-bank zeroing path is necessary to avoid leaking stale state when only 64 PPIs exist.

## Test/Build Signals
- `BUILD_BUG_ON(VGIC_V5_NR_PRIVATE_IRQS % 64)` is the main compile-time structural check.
- The file is short and register-dense, so successful compilation against current register definitions is a strong integration signal.
