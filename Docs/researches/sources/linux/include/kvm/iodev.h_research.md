# Research: sources/linux/include/kvm/iodev.h

## Purpose
This header defines KVM's generic in-kernel I/O device dispatch interface for memory or port-like transactions handled under KVM slots locking.

## Important APIs/Data Structures
`struct kvm_io_device_ops` contains optional `read`, `write`, and `destructor` callbacks. `struct kvm_io_device` stores an ops pointer. Inline helpers are `kvm_iodevice_init()`, `kvm_iodevice_read()`, and `kvm_iodevice_write()`.

## Control Flow
Device registration code initializes the ops pointer. On a guest I/O transaction, dispatchers call read/write; if the callback exists its return value decides whether the transaction was handled, otherwise helpers return `-EOPNOTSUPP`.

## Dependencies
It depends on KVM address types and Linux errno values.

## Integration Points
VGIC MMIO devices, in-kernel emulated devices, and KVM bus dispatch code embed this structure.

## Risks
Callbacks run under KVM slots locking, so implementations must avoid lock inversions and long blocking paths. Returning nonzero passes the transaction onward, so error-code semantics must be coordinated with dispatchers.

## Test/Build Signals
Unit or selftests should validate handled/unhandled read/write paths, missing callback behavior, and destructor invocation by bus/device teardown code.
