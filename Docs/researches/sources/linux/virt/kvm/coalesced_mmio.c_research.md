# Research: sources/linux/virt/kvm/coalesced_mmio.c

## Purpose
Common KVM coalesced MMIO device support, buffering guest MMIO writes for userspace consumption.

## Important APIs/data structures
Defines init/free helpers, MMIO zone registration management, and a `kvm_io_device` write path/destructor.

Observed top-level signals: `static void coalesced_mmio_destructor(struct kvm_io_device *this)`, `int kvm_coalesced_mmio_init(struct kvm *kvm)`, `void kvm_coalesced_mmio_free(struct kvm *kvm)`.

## Control flow
Initialization creates coalesced MMIO state; writes matching registered zones are appended to a ring; teardown unregisters devices and frees memory.

## Dependencies
Uses KVM io device interfaces, `linux/kvm_host.h`, slab allocation, KVM UAPI types, and `coalesced_mmio.h`.

## Integration points
Used by KVM ioctls and memory bus code to reduce exits for selected MMIO regions.

## Risks
Ring full handling and zone overlap checks affect guest/userspace correctness; teardown must unregister all zones.

## Test/build signals
KVM coalesced MMIO selftests or device-model tests should observe buffered writes in the userspace ring.
