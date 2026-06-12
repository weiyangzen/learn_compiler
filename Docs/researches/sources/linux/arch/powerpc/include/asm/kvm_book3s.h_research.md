# Research: sources/linux/arch/powerpc/include/asm/kvm_book3s.h

## Purpose
Acts as the main Book3S KVM architecture header. It defines Book3S guest/vcore/MMU data structures, publishes the large API surface for hash and radix MMU handling, interrupt injection, nested virtualization support, and exposes many inline accessors over shared guest state.

## Important APIs/Data Structures
Core structures are `struct kvmppc_bat`, `struct kvmppc_sid_map`, `struct hpte_cache`, `struct kvmppc_vcore`, and `struct kvmppc_vcpu_book3s`. Important APIs span MMU setup (`kvmppc_mmu_*`, radix helpers, dirty-log helpers), interrupt injection (`kvmppc_book3s_queue_irqprio`, `kvmppc_inject_interrupt`), HPT operations, nested capability helpers, and a large family of register/timebase accessor inlines.

## Control Flow
Control flow is mostly split at compile time between PR/HV, 32-bit/64-bit, and nested-v1/nested-v2 support. At runtime the structures support a typical loop of vCPU entry, segment/page translation, fault or interrupt classification, optional HPT/radix page instantiation, and resume through vcore scheduling state.

## Dependencies
The header depends on generic KVM types, Book3S assembly constants, guest-state buffer support, and the subordinate `kvm_book3s_32.h` or `kvm_book3s_64.h` specializations. Many declarations also assume types from `kvm_host.h` and MMU/page-table infrastructure.

## Integration Points
It is the integration nexus for nearly every Book3S KVM source file: guest state save/restore, MMU backends, interrupt controllers, nested hypervisor support, debugfs hooks, and user/kernel register access paths all meet here.

## Risks
The risk surface is large because this header encodes shared structure layout and exposes many inlines that bypass abstraction layers. Regressions tend to be architecture-specific: PR vs HV, 32-bit vs 64-bit, radix vs hash, or nested-v2 guest-state dirtiness tracking.

## Test/Build Signals
Build signals should cover the full KVM Book3S matrix, especially `CONFIG_KVM_BOOK3S_PR_POSSIBLE`, `CONFIG_KVM_BOOK3S_HV_POSSIBLE`, and nested-virtualization options. Runtime signals include guest boot on hash and radix, interrupt delivery, dirty-log collection, and nested guest register synchronization.
