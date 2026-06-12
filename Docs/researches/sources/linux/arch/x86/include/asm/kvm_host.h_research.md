# Research: sources/linux/arch/x86/include/asm/kvm_host.h

## Purpose
Defines the x86-specific KVM host contract. This header is the main shape of KVM's x86 backend: it names request bits, register enums, MMU and PMU state, Hyper-V and Xen per-vCPU state, the large `kvm_vcpu_arch`/`kvm_arch` aggregates, and the vendor operation tables that `kvm-intel` and `kvm-amd` fill in.

## Important APIs/Data Structures
- `enum kvm_reg`, the `VCPU_SREG_*` indexes, and the `EMULTYPE_*` flags define common register and emulator numbering shared across x86 KVM code.
- `union kvm_mmu_page_role`, `union kvm_mmu_extended_role`, `struct kvm_mmu`, and `struct kvm_mtrr` describe shadow/TDP MMU identity, roots, permissions, and guest memory typing.
- `struct kvm_pmc`, `struct kvm_pmu`, `struct kvm_vcpu_hv`, `struct kvm_vcpu_xen`, `struct kvm_vcpu_arch`, and `struct kvm_arch` are the major long-lived state holders for virtual CPU execution.
- `struct kvm_x86_ops`, `struct kvm_x86_nested_ops`, and `struct kvm_x86_init_ops` define the vendor hook tables that abstract VMX/SVM differences through static calls.
- Inline helpers such as `kvm_arch_alloc_vm()`, `kvm_arch_flush_remote_tlbs()`, `kvm_mmu_unprotect_gfn_and_retry()`, `kvm_set_apicv_inhibit()`, and `kvm_inject_gp()` provide small cross-file entry points.

## Control Flow
- The usual execution path is request-driven: vCPU request bits such as `KVM_REQ_MMU_SYNC`, `KVM_REQ_EVENT`, `KVM_REQ_TLB_FLUSH_GUEST`, and `KVM_REQ_APICV_UPDATE` accumulate deferred work that vendor run loops service around guest entry and exit.
- Address translation and faults flow through the `struct kvm_mmu` function pointers. The backend fills `page_fault`, `gva_to_gpa`, and `inject_page_fault`, while common helpers route CR updates, invalidations, and MMU root turnover.
- Instruction interception uses common emulator entry points such as `kvm_emulate_instruction()`, `kvm_emulate_rdmsr()`, `kvm_emulate_monitor()`, and `kvm_emulate_halt()`, then escalates to userspace exits or exception injection when needed.
- Interrupt/APIC virtualization uses inhibit bits, IOAPIC scan requests, APICv activation helpers, and Hyper-V/Xen substructures to decide whether work is posted, synthesized, or reflected to userspace.

## Dependencies
- Pulls in generic KVM headers, MMU notifier types, perf, pvclock, irq bypass, and workqueue support from `linux/`.
- Consumes x86 architectural definitions from `asm/apic.h`, `asm/mtrr.h`, `asm/msr-index.h`, `asm/msr.h`, `asm/kvm_page_track.h`, and `asm/kvm_vcpu_regs.h`.
- Includes Hyper-V protocol types through `hyperv/hvhdk.h`, which is why Hyper-V-specific state is directly embedded in the common x86 KVM structs.

## Integration Points
- Vendor modules integrate through `kvm_x86_vendor_init()`, the static-call declarations in `asm/kvm-x86-ops.h`, and the operation tables declared here.
- Userspace-visible x86 behavior such as CPUID filtering, MSR emulation, async page faults, PV clocks, Hyper-V exits, and APIC layout all depend on fields and helpers exported by this header.
- The MMU layer, LAPIC/IOAPIC code, performance monitoring, nested virtualization, and confidential guest support all share this header as their common state vocabulary.

## Risks
- This header is a very large contract surface. Small field or flag changes can silently break vendor backends, nested virtualization, or userspace ABI assumptions.
- Several helpers rely on subtle synchronization rules around MMU roots, APICv inhibit state, async PF queues, and Hyper-V TLB flush FIFOs. Misusing them can create stale translations or lost interrupts.
- Many definitions are config-sensitive: SMM, Hyper-V, Xen, private memory, APICv, and 32-bit vs 64-bit builds all change structure layout or available helpers.

## Test/Build Signals
- Strong build-time signals are the many `CONFIG_KVM_*`, `CONFIG_HYPERV`, `CONFIG_KVM_XEN`, and `CONFIG_X86_64` guards spread throughout the file.
- Runtime/vendor integration is visible through `kvm_x86_vendor_init()`, `kvm_mmu_vendor_module_init()`, and the static-call machinery for `kvm_x86_ops` and PMU hooks.
- The presence of request bits, stats structs, and emulation entry points indicates the file is exercised by KVM selftests, userspace VMMs, and architecture-specific KVM module initialization.
