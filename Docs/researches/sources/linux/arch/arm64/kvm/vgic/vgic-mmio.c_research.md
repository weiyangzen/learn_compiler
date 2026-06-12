# Research: sources/linux/arch/arm64/kvm/vgic/vgic-mmio.c

## Purpose
This file implements the shared MMIO engine for VGIC register emulation. It provides generic read/write handlers for common interrupt state, MMIO bus endianness conversion, register-region lookup, guest/userspace access dispatch, and distributor iodev registration. Variant-specific files supply register tables; this file makes them executable.

## Important APIs/data structures
Key exported helpers include `vgic_mmio_read_*` and `vgic_mmio_write_*` routines for group, enable, pending, active, priority, and config state. `vgic_read_irq_line_level_info()` and `vgic_write_irq_line_level_info()` expose line-level save/restore state for KVM device userspace APIs.

`vgic_find_mmio_region()` and `vgic_get_mmio_region()` map guest addresses onto `struct vgic_register_region` entries. `vgic_uaccess()` routes userspace register access through the same tables, using optional `uaccess_*` overrides where migration/state ABI differs from guest-visible semantics.

`kvm_io_gic_ops` is the integration object registered with KVM’s MMIO bus. `vgic_register_dist_iodev()` selects the v2 or v3 distributor table and binds it onto the bus.

## Control flow
The main runtime path is:
1. KVM MMIO exits call `dispatch_mmio_read()` or `dispatch_mmio_write()` via `kvm_io_gic_ops`.
2. The code converts bus endianness, finds the active region, and selects the target object based on `iodev_type` (`CPUIF`, `DIST`, `REDIST`, or `ITS`).
3. The region callback updates `struct vgic_irq` state, queueing or synchronizing interrupts as needed.

Shared handlers encode several important policy choices:
- Pending reads distinguish guest MMIO from userspace migration semantics, especially for GICv3 LPIs and mapped level interrupts.
- Active-state writes may halt/resume the guest when touching shared or migratable state to avoid racing with in-flight LR synchronization.
- Priority/config writes update software shadow state only; callers higher in the stack decide when to reload hardware state.

## Dependencies
This file depends heavily on `vgic.h` helpers such as `vgic_get_vcpu_irq()`, `vgic_get_irq()`, `vgic_queue_irq_unlock()`, `vgic_irq_set_phys_active()`, `vgic_irq_set_phys_pending()`, `vgic_get_phys_line_level()`, and VMCR backends in `vgic-v2.c`, `vgic-v3.c`, and `vgic-v5.c`. It also uses the KVM MMIO bus interfaces from `kvm/iodev.h`.

## Integration points
This is the hub beneath `vgic-mmio-v2.c`, `vgic-mmio-v3.c`, and the ITS MMIO table in `vgic-its.c`. Userspace register access from `vgic-kvm-device.c` ultimately lands here through `vgic_uaccess()`. Runtime LR and CPU interface state stay coherent because this code cooperates with backend-specific `vgic_*_set_vmcr()` and active/pending fold logic.

## Risks
The largest risk is concurrency. Many paths combine KVM-wide mutexes with per-IRQ spinlocks and must avoid racing with vCPU run/put synchronization. The active-state helpers explicitly stop the guest in some cases because stale LR state could otherwise overwrite userspace changes. Another risk is semantic divergence between guest-visible MMIO and migration ABI, particularly around GICv2 SGIs, mapped level interrupts, and GICv3 LPIs.

## Test/build signals
Build signals are strong because every VGIC MMIO backend and KVM device register path depends on this file. Runtime signals include successful MMIO bus registration, correct distributor access, migration save/restore through userspace register APIs, and correct interrupt reinjection after state writes. No standalone selftest lives here.
