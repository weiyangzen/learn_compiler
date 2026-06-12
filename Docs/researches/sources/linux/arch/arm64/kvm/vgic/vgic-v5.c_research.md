# Research: sources/linux/arch/arm64/kvm/vgic/vgic-v5.c

## Purpose
This file implements the emerging VGICv5 backend centered on the GICv5 system-register CPU interface and direct PPI management. It probes GICv5 capabilities, constrains the guest-visible PPI model, manages VMCR/APR save-restore, and synchronizes hardware-driven PPI state with KVM’s software IRQ objects.

## Important APIs/data structures
The file revolves around `static struct vgic_v5_ppi_caps ppi_caps`, which records implemented host PPIs. Key APIs are:
- Probe/init/map: `vgic_v5_probe()`, `vgic_v5_init()`, `vgic_v5_map_resources()`, `vgic_v5_finalize_ppi_state()`
- VMCR/state: `vgic_v5_reset()`, `vgic_v5_get_vmcr()`, `vgic_v5_set_vmcr()`, `vgic_v5_restore_state()`, `vgic_v5_save_state()`
- PPI behavior: `vgic_v5_set_ppi_dvi()`, `vgic_v5_set_ppi_ops()`, `vgic_v5_has_pending_ppi()`, `vgic_v5_fold_ppi_state()`, `vgic_v5_flush_ppi_state()`
- Run-loop hooks: `vgic_v5_load()`, `vgic_v5_put()`

`vgic_v5_ppi_irq_ops` is the custom IRQ-ops table installed on guest-visible PPIs.

## Control flow
The setup path is:
1. `vgic_v5_probe()` registers the pure v5 device when allowed, then optionally registers a v3-legacy compatibility device if the host supports legacy GCIE compatibility.
2. `vgic_v5_init()` rejects nested-v5 VMs and initializes the userspace-drivable PPI mask.
3. `vgic_v5_finalize_ppi_state()` inspects vCPU0’s PPI ownership/configuration to decide which PPIs are guest-visible and whether they are level-triggered.

At runtime, PPIs bypass the normal AP-list model:
1. Entry uses `vgic_v5_flush_ppi_state()` and `vgic_v5_load()` to program pending state and restore VMCR/APR state.
2. Exit uses `vgic_v5_put()` and `vgic_v5_fold_ppi_state()` to merge hardware active/pending transitions back into shadow IRQ state.
3. Queueing a guest-visible PPI directly kicks the target vCPU instead of enqueueing onto a VGIC LR list.

## Dependencies
This file depends on KVM VGIC core helpers from `vgic.h`, low-level hyp save/restore helpers for v5 state, and host CPU capability checks from the arm64 capability framework. It also uses PMU capability queries and GICv5 architectural definitions from `arm-vgic-info.h`.

## Integration points
`vgic-kvm-device.c` exposes the v5 KVM device API. The common MMIO/VMCR helper layer in `vgic-mmio.c` delegates v5 VMCR access here. Core IRQ setup code can install `vgic_v5_ppi_irq_ops` on guest PPIs so direct injection and queueing semantics match the v5 model.

## Risks
This backend is newer and narrower than v2/v3. It rejects nested GICv5 VMs, assumes only a subset of PPIs are exposed, and relies on new hardware save/restore paths. The split between directly managed hardware PPIs and software shadow state is delicate: syncing priorities only on some paths, or mishandling residency around WFI, could lose state.

## Test/build signals
Signals include successful v5 device registration, optional legacy-v3 compatibility registration, correct PPI-mask finalization, and working state save/restore around guest run and WFI transitions. There are no in-file tests, and feature availability is strongly gated by host CPU capabilities.
