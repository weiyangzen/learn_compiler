# Research: sources/linux/tools/testing/selftests/kvm/coalesced_io_test.c

## Purpose
This selftest validates KVM coalesced MMIO, and coalesced PIO on x86_64. It checks that registered I/O regions fill the kernel coalesced I/O ring, that the ring exits before overwriting its final free slot, and that unregistering regions returns accesses to normal exits.

## Important APIs/Data Structures
- `struct kvm_coalesced_io` stores the coalesced ring pointer, ring size, MMIO GPA/HVA, and optional PIO port.
- `struct kvm_coalesced_mmio_ring` and `struct kvm_coalesced_mmio` are inspected directly through the vCPU run page offset returned by `KVM_CAP_COALESCED_MMIO`.
- `has_pio` is compile-time enabled only on `__x86_64__`.

## Control Flow
`main()` requires coalesced MMIO and, on x86_64, coalesced PIO. It creates a one-vCPU VM, computes the ring address and size, identity maps an arbitrary MMIO GPA, syncs the I/O descriptor to the guest, then runs `test_coalesced_io()` for every possible ring start index. Guest code repeatedly writes `ring_size - 1` entries to registered regions, triggers an exit on the next write, performs a ucall, then performs non-coalesced writes. Host helpers verify the exit type, ring full-minus-one invariant, entry order, payload data, and unregister behavior.

## Dependencies
The file depends on KVM selftest VM/vCPU helpers, processor I/O helpers, `ucall_common.h`, Linux size macros, and architecture-specific `outl()` support for PIO on x86_64.

## Integration Points
It integrates with `kvm_vm_register_coalesced_io()` and `kvm_vm_unregister_coalesced_io()`, the vCPU `struct kvm_run` shared page, MMIO/PIO exit decoding, and the selftest ucall mechanism.

## Risks
The test relies on exact ring sizing from host page size and KVM's one-empty-entry ring policy. PIO validation is architecture-specific. The chosen MMIO GPA must not collide with memslots and is mapped explicitly at 4 GiB.

## Test/Build Signals
Unsupported capabilities skip via `TEST_REQUIRE`. Passing requires every ring start offset to produce expected ring contents and normal exits after unregister. Build on non-x86 excludes PIO-specific code.
