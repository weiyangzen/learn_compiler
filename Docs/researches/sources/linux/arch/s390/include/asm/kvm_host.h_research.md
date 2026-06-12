# Research: sources/linux/arch/s390/include/asm/kvm_host.h

## Purpose
Acts as the main architecture contract for KVM on s390, defining guest/VCPU state containers, interrupt models, statistics, request bits, protected-virtualization surfaces, and arch hooks consumed by the generic KVM core.

## Important APIs/data structures
This header is dominated by large state types: `struct kvm_vcpu_stat`, `struct kvm_s390_interrupt_info`, `struct kvm_s390_local_interrupt`, `struct kvm_s390_float_interrupt`, `struct kvm_vcpu_arch`, `struct kvm_arch`, `struct kvm_s390_crypto`, `struct kvm_s390_gisa`, and `struct kvm_s390_pv`. Key APIs include `sie64a()`, `kvm_s390_enter_exit_sie()`, `kvm_s390_gisc_register()`, async page-fault hooks, crypto mask hooks, and various inline arch stubs for memslot/shadow interactions.

## Control flow
The header describes the entire VCPU execution flow around SIE: request bits are queued in `vcpu->requests`, guest execution enters through `sie64a()`/`kvm_s390_enter_exit_sie()`, exits are classified using interruption/program-code enums, floating and local interrupts are queued in priority order, and supporting subsystems like async page faults, crypto virtualization, GISA/GIB interrupt delivery, and protected virtualization feed that loop.

## Dependencies
Depends broadly on Linux KVM core types, timers, interrupts, PCI, MMU notifier state, and several s390-specific subsystems including FPU handling, interrupt subclasses, guarded storage, and the lower-level SIE layout from `asm/kvm_host_types.h`.

## Integration points
This is the hub between generic KVM, s390 MMU/gmap code, interrupt delivery, zPCI passthrough hooks, AP/crypto virtualization, SIE entry code, and protected-virtualization support. Many other arch files include this one to reach the canonical s390 KVM type graph.

## Risks
Because it centralizes almost every KVM/s390 contract, interface drift here is high impact. Incorrect interrupt priority definitions, stale request bits, or layout mismatches in `kvm_vcpu_arch` and `kvm_arch` can break guest execution, migration, passthrough, or protected virtualization in configuration-specific ways.

## Test/build signals
Signals come from broad KVM build coverage and runtime guest execution across normal SIE, interrupt-heavy guests, migration, async page faults, zPCI passthrough, and PV-enabled guests. This header has many config-conditioned surfaces, so matrix testing matters.
