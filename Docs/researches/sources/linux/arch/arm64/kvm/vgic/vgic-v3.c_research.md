# Research: sources/linux/arch/arm64/kvm/vgic/vgic-v3.c

## Purpose
This file implements the main VGICv3 runtime backend: LR encoding/decoding, VMCR management, LPI pending-table synchronization, redistributor layout validation, CPU-interface trap policy, hardware probing, and vCPU load/put flows. It is the central execution backend for both native v3 guests and v2-on-v3 compatibility mode.

## Important APIs/data structures
Key APIs include:
- LR runtime: `vgic_v3_configure_hcr()`, `vgic_v3_fold_lr_state()`, `vgic_v3_deactivate()`, `vgic_v3_populate_lr()`, `vgic_v3_clear_lr()`
- CPU interface state: `vgic_v3_set_vmcr()`, `vgic_v3_get_vmcr()`, `vgic_v3_reset()`, `vcpu_set_ich_hcr()`
- LPI and pending-table support: `vgic_v3_lpi_sync_pending_status()`, `vgic_v3_save_pending_tables()`
- Redistributor layout helpers: `vgic_v3_rdist_overlap()`, `vgic_v3_check_base()`, `vgic_v3_rdist_free_slot()`, `vgic_v3_rdist_region_from_index()`, `vgic_v3_map_resources()`
- Probe/load/put: `vgic_v3_probe()`, `vgic_v3_load()`, `vgic_v3_put()`

Global configuration uses `kvm_vgic_global_state`, static keys for trap/compat mode, and early parameters controlling trap policy and GICv4 enablement.

## Control flow
The runtime flow mirrors v2 conceptually but with richer hardware behavior:
1. `vgic_v3_configure_hcr()` derives trap and maintenance bits from the ap-list summary and active-SPI state.
2. IRQs are encoded into 64-bit ICH LRs by `vgic_v3_compute_lr()` and written before guest entry.
3. On exit, `vgic_v3_fold_lr_state()` merges LR state back into software IRQ objects and handles extra deactivations through `EOICOUNT` when EOImode requires it.
4. `vgic_v3_load()` / `vgic_v3_put()` save and restore APR/VMCR state, activate/deactivate traps, and delegate to nested or GICv4 hooks when required.

Initialization flow is also substantial: `vgic_v3_probe()` discovers hardware features, optionally exposes v2 compatibility, enables trap workarounds for broken CPUs, and registers KVM device models.

## Dependencies
This file depends on `vgic-mmio.c` and `vgic-mmio-v3.c` for MMIO-visible state, `vgic-v3-nested.c` for nested run paths, `vgic-v4.c` for direct-injection residency management, and low-level hyp/sysreg helpers in `asm/kvm_hyp.h` and `asm/kvm_asm.h`.

## Integration points
It is the primary backend selected by `vgic-kvm-device.c` for v3 devices. System-register emulation, MMIO redistributor state, ITS LPI handling, and optional GICv4 residency all converge here. It also exposes compatibility hooks for v2 guests running on v3-capable hardware.

## Risks
This file carries the highest execution-path complexity in the subset. Risks include LR state races, EOImode-dependent deactivation corner cases, host-specific trap workarounds, and pending-table save behavior when GICv4/GICv4.1 VLPIs are active. The code also has multiple hardware-mode branches: native v3, v2 compatibility, protected KVM restrictions, nested virtualization, and direct-injection features.

## Test/build signals
Signals include successful probe/registration of v3 and optional v2-compat devices, correct guest entry/exit on v3 hardware, working redistributor validation, and successful pending-table save for migration. The early-param trap logging also provides a runtime signal when reduced-performance trap modes are enabled. No file-local tests exist.
