# Research: sources/linux/arch/arm64/kvm/vgic/vgic-init.c

## Purpose
This file owns VGIC lifecycle management for arm64 KVM: early setup, device creation, private IRQ allocation, distributor/vCPU initialization, lazy and explicit init, MMIO resource mapping, teardown, maintenance interrupt hooks, and final adjustment of guest ID registers to match the selected virtual GIC model.

## Important APIs/data structures
- Public lifecycle functions:
  `kvm_vgic_early_init()`, `kvm_vgic_create()`, `kvm_vgic_vcpu_init()`, `vgic_init()`, `vgic_lazy_init()`, `kvm_vgic_map_resources()`, `kvm_vgic_vcpu_destroy()`, `kvm_vgic_destroy()`, `kvm_vgic_finalize_idregs()`, `kvm_vgic_cpu_up()`, `kvm_vgic_cpu_down()`, `kvm_vgic_init_cpu_hardware()`, `vgic_set_kvm_info()`.
- Core private helpers:
  `kvm_vgic_dist_init()`, `vgic_allocate_private_irqs_locked()`, `vgic_allocate_private_irq()`, `vgic_v5_allocate_private_irq()`, `kvm_vgic_vcpu_reset()`, `kvm_vgic_dist_destroy()`, `__kvm_vgic_vcpu_destroy()`, `vgic_maintenance_handler()`.
- Important state:
  `struct vgic_dist`, per-vCPU `struct vgic_cpu`, global `kvm_vgic_global_state`, and external `struct gic_kvm_info *gic_kvm_info`.
- Constant:
  `DEFAULT_MI_INTID` for the maintenance interrupt PPI.

## Control flow
- Creation flow:
  `kvm_vgic_create()` runs under VM/vCPU exclusion, checks model availability and vCPU count limits, rejects already-run VMs, selects the VGIC model, finalizes guest ID registers, allocates per-vCPU private IRQ arrays, and performs model-specific follow-up such as direct-SGI capability or timer re-init for GICv5.
- Initialization flow:
  `vgic_init()` freezes SPI count, allocates distributor IRQ state for non-v5 models or calls `vgic_v5_init()`, optionally sets up v4 direct interrupt support, resets each vCPU CPU-interface state, installs default IRQ routing, registers debugfs, and marks the VGIC initialized.
- VCPU setup flow:
  `kvm_vgic_vcpu_init()` prepares per-vCPU lists/locks, allocates private IRQs if needed, and for GICv3 registers the redistributor iodev.
- Resource mapping flow:
  `kvm_vgic_map_resources()` maps guest MMIO resources on first use, chooses the right model-specific mapper, optionally registers distributor iodevs, and publishes readiness with release semantics.
- Destruction flow:
  per-vCPU teardown flushes pending LPIs, frees private IRQs, and unregisters redistributors when needed; VM teardown destroys debugfs, all vCPU state, distributor state, xarrays, redist regions, and direct-injection setup.
- Feature-model flow:
  `kvm_vgic_finalize_idregs()` edits guest ID registers so GIC/GCIE fields reflect the chosen virtual interrupt controller.

## Dependencies
- KVM core locking and VM/vCPU management from `linux/kvm_host.h`.
- VGIC internals from `kvm/arm_vgic.h` and local `vgic.h`.
- Timer subsystem through `kvm_timer_init_vm()` for GICv5 interactions.
- MMIO/iodev mapping helpers from model-specific VGIC implementations.

## Integration points
- Triggered by userspace via `KVM_CREATE_IRQCHIP` or `KVM_CREATE_DEVICE`.
- Interacts with vCPU creation/destruction, timer initialization, IRQ routing, direct virtual interrupt injection, redistributor/dist iodev registration, and guest-visible ID register setup.
- Supplies CPU up/down and hardware-init hooks that are used during host CPU online/offline and KVM hardware bring-up.

## Risks
- Lock ordering is intricate: VM lock, all-vCPU mutexes, `config_lock`, and `slots_lock` are deliberately coordinated. Changes here can introduce deadlocks or inconsistent partially initialized state.
- The file mixes VM-wide and per-vCPU lifecycles. Errors in failure unwinding can leak IRQ state, leave stale redistributor pointers, or expose a half-created VGIC to runtime code.
- Guest ABI is affected by both MMIO layout and ID register fields; mismatches between created model and advertised feature registers would confuse userspace and guests.

## Test/build signals
- Build signal: this file ties together many model-specific helpers (`vgic_v2_*`, `vgic_v3_*`, `vgic_v4_*`, `vgic_v5_*`) and will fail quickly if interfaces drift.
- Userspace API signal: creating a VGIC device, configuring redistributors, and starting vCPUs depend directly on these paths.
- Runtime signal: first-vCPU-run mapping, maintenance interrupt behavior, default IRQ routing, and debugfs file creation provide observable signs that initialization succeeded.
