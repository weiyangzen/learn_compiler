# Research: sources/linux/arch/powerpc/kvm/powerpc.c

## Purpose
Acts as the generic PowerPC KVM architecture glue layer. It exposes VM/vCPU lifecycle hooks, capability reporting, MMIO completion, ioctl handling, interrupt plumbing, LPID allocation, and registration points that defer subarchitecture-specific work through `kvmppc_ops`.

## Important APIs/Data Structures
Key globals are `kvmppc_hv_ops` and `kvmppc_pr_ops`, which select the active backend. High-value entry points include `kvmppc_prepare_to_enter()`, `kvmppc_kvm_pv()`, `kvmppc_emulate_mmio()`, `kvmppc_st()/ld()`, `kvm_arch_init_vm()/destroy_vm()`, `kvm_vm_ioctl_check_extension()`, `kvm_arch_vcpu_create()/destroy()`, `kvm_arch_vcpu_ioctl_run()`, `kvm_vcpu_ioctl_interrupt()`, `kvm_arch_vm_ioctl()`, `kvmppc_alloc_lpid()/free_lpid()/init_lpid()`, and the one-reg/MMIO helper family. Much of the file manipulates `vcpu->arch` fields that carry deferred MMIO state, interrupt state, and backend-private run results.

## Control Flow
VM creation selects HV or PR ops, pins the owning module, and calls subarch init. Guest run entry uses `kvmppc_prepare_to_enter()` to process signals, pending requests, and backend pre-entry work before entering guest mode. If a prior MMIO exit left deferred state, `kvm_arch_vcpu_ioctl_run()` completes scalar or repeated VSX/VMX transfers before re-entering the guest. MMIO access helpers first try backend direct load/store hooks, then use translation plus guest memory access, and finally fall back to userspace MMIO exits. Capability and ioctl handling largely decode userspace requests locally, then route subarch-specific pieces through the installed ops table.

## Dependencies
Depends broadly on KVM core, PowerPC platform code, `timing.h`, and many optional subsystems such as MPIC, XICS/XIVE, Book3S HV services, IOMMU/TCE support, and firmware CPU-characteristic queries. It also creates the tracepoints defined in `trace.h` via `CREATE_TRACE_POINTS`.

## Integration Points
Every listed subarchitecture file plugs into this one through `kvmppc_ops`. `e500mc.c` publishes a PR backend here; MMIO emulation in `emulate_loadstore.c` and instruction emulation in `emulate.c` rely on helper functions defined here; interrupt-controller devices like `mpic.c` are enabled through vCPU capabilities and VM irqchip interfaces exposed here.

## Risks
This file is a dense policy layer with many config-dependent branches, so regressions often show up only on specific BookE/Book3S/HV/PR combinations. Deferred MMIO completion for VSX/VMX is especially stateful and can break guest register contents if copy counts or offsets drift. The capability-reporting matrix is another risk area because userspace depends on exact semantics when deciding guest ABI and device setup.

## Test/Build Signals
Build signals are strong: this file exports many architecture hooks and the `kvm_ppc_instr` tracepoint symbol. Validation should cover backend selection, guest-run reentry after MMIO, capability probing, one-reg access, PV hypercalls, irqchip enablement, and LPID allocation/teardown. Tracepoints from `trace.h` also make request handling and emulation paths observable.
