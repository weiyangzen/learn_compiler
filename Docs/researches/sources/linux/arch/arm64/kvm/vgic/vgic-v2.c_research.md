# Research: sources/linux/arch/arm64/kvm/vgic/vgic-v2.c

## Purpose
This file implements the runtime backend for VGICv2 list-register handling, VMCR/APR save-restore, resource mapping, and hardware probing. It turns abstract `struct vgic_irq` state into GICH LR entries and synchronizes the virtual CPU interface around guest entry and exit.

## Important APIs/data structures
The key APIs are:
- LR lifecycle: `vgic_v2_init_lrs()`, `vgic_v2_fold_lr_state()`, `vgic_v2_populate_lr()`, `vgic_v2_clear_lr()`
- Deactivation and state synthesis: `vgic_v2_deactivate()`, `vgic_v2_compute_lr()`
- CPU interface state: `vgic_v2_set_vmcr()`, `vgic_v2_get_vmcr()`, `vgic_v2_reset()`
- Resource and probe paths: `vgic_v2_map_resources()`, `vgic_v2_probe()`
- Run-loop state sync: `vgic_v2_save_state()`, `vgic_v2_restore_state()`, `vgic_v2_load()`, `vgic_v2_put()`

The implementation uses `struct vgic_v2_cpu_if` inside each vCPU and global hardware mappings in `kvm_vgic_global_state`.

## Control flow
The main runtime cycle is:
1. Pending `struct vgic_irq` objects are converted into LR values with `vgic_v2_compute_lr()` and installed with `vgic_v2_populate_lr()`.
2. After guest execution, `vgic_v2_fold_lr_state()` walks used LRs, merges active/pending transitions back into software IRQ state, and replays extra deactivations based on `EOICOUNT`.
3. `vgic_v2_save_state()` and `vgic_v2_restore_state()` synchronize VMCR, HCR, and LR arrays to/from hardware registers around scheduling.

`vgic_v2_probe()` discovers and maps the physical GICH/GICV resources, while `vgic_v2_map_resources()` validates guest IPA layout and registers the MMIO CPU interface iodev.

## Dependencies
This file depends on the core VGIC queueing and IRQ helpers in `vgic.h`, MMIO iodev setup from `vgic-mmio-v2.c`, and KVM hyp I/O mapping helpers. It also consumes global architectural information from firmware-provided `struct gic_kvm_info`.

## Integration points
The common VGIC scheduler and ap-list code call into this backend for LR population/folding and VMCR management. `vgic-kvm-device.c` selects this model for v2 devices, and `vgic-mmio-v2.c` provides the distributor/CPU interface ABI that reflects the state managed here.

## Risks
GICv2 LR semantics are narrower than the software model, especially around SGI source tracking, five-bit priorities, and pending+active combinations for hardware and level-triggered interrupts. The code explicitly works around these limitations, but migration and cross-CPU deactivate flows remain fragile areas. The optional trapping fallback for unsafe GICV mappings also changes performance behavior significantly.

## Test/build signals
Build signals include successful probing and registration of the v2 KVM device and MMIO CPU interface. Runtime signals are correct LR save/restore, deactivation behavior through DIR/MMIO, and correct operation when host firmware only allows trapped CPU-interface access. There are no direct tests in this file.
