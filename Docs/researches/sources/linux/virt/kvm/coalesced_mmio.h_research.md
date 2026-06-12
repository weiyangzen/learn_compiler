# Research: sources/linux/virt/kvm/coalesced_mmio.h

## Purpose
Header definitions for common KVM coalesced MMIO support.

## Important APIs/data structures
Declares coalesced MMIO zone/list structures and init/free prototypes.

Observed top-level signals: `#define __KVM_COALESCED_MMIO_H__`, `static inline int kvm_coalesced_mmio_init(struct kvm *kvm) { return 0; }`, `static inline void kvm_coalesced_mmio_free(struct kvm *kvm) { }`.

## Control flow
No standalone flow; included by implementation and KVM code that manages coalesced MMIO zones.

## Dependencies
Uses Linux list types and KVM host/UAPI types through includers.

## Integration points
Defines the local contract between `coalesced_mmio.c` and the wider KVM subsystem.

## Risks
Structure layout must stay aligned with code that walks zone lists and userspace ABI buffers.

## Test/build signals
KVM builds with coalesced MMIO support should compile all users of this header.
