# Research: sources/linux/arch/arm64/kvm/vgic/vgic.c

## Purpose
This file is the core ARM64 KVM VGIC runtime. It owns virtual IRQ lookup, injection, pending-list management, guest LR population, hardware state save/restore, and the bridge between generic KVM execution and VGIC v2/v3/v5 backends.

## Important APIs/Data Structures
`kvm_vgic_global_state` records host VGIC capabilities and LR counts. Key APIs are `vgic_get_irq()`, `vgic_get_vcpu_irq()`, `kvm_vgic_inject_irq()`, `kvm_vgic_map_phys_irq()`, `kvm_vgic_sync_hwstate()`, `kvm_vgic_flush_hwstate()`, and `kvm_vgic_vcpu_pending_irq()`. The important state carriers are `struct vgic_irq`, `struct vgic_cpu`, `struct vgic_dist`, the LPI xarray, and each vCPU's `ap_list_head`.

## Control Flow
The file documents a strict lock hierarchy from `kvm->lock` down to `vgic_irq->irq_lock`. IRQ delivery flows through lookup, `vgic_validate_injection()`, pending/level updates, `vgic_queue_irq_unlock()`, insertion into a target vCPU `ap_list`, and later LR packing in `vgic_flush_lr_state()`. Guest exit flows through `kvm_vgic_sync_hwstate()`, state folding, and `vgic_prune_ap_list()`. Guest entry flows through `kvm_vgic_flush_hwstate()`, LR rebuild, backend state restore, and optional direct IRQ commit.

## Dependencies
Direct dependencies are Linux IRQ/KVM core headers, `asm/kvm_hyp.h`, local `vgic.h`, and tracepoints from `trace.h`. It also depends on backend hooks declared in `vgic.h` such as `vgic_v2_*`, `vgic_v3_*`, `vgic_v5_*`, and direct IRQ helpers.

## Integration Points
This is the implementation side of the interfaces declared in [`sources/linux/arch/arm64/kvm/vgic/vgic.h`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/kvm/vgic/vgic.h). It integrates with KVM run-loop load/put paths, in-kernel irqchip mapping, LPI/ITS handling, nested virtualization requests, and host IRQ chip state via `irq_set_irqchip_state()` and `irq_get_irqchip_state()`.

## Risks
The main risks are lock-order violations, stale `ap_list` membership during affinity changes, refcount bugs on LPIs, incorrect LR overflow heuristics, and mismatched resampling of mapped level interrupts. The code explicitly handles nested virtualization, direct injection, and hardware/backend differences, so regressions tend to be subtle state-machine errors rather than simple API mistakes.

## Test/Build Signals
There is no local selftest here; confidence comes from successful KVM/irqchip builds, tracepoint availability, and runtime behavior across v2/v3/v5 configurations. Useful signals are whether `kvm_vgic_*load/put/sync/flush*` link cleanly against backend objects and whether guest IRQ delivery, migration between vCPUs, and mapped IRQ resampling behave correctly.
