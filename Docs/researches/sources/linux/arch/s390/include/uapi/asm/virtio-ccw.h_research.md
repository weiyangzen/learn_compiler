# Research: sources/linux/arch/s390/include/uapi/asm/virtio-ccw.h

## Purpose
This header exports a minimal KVM/s390 virtio-ccw UAPI surface.

## Important APIs/data structures
There are no structs or functions. The significant constants are `KVM_VIRTIO_CCW_RING_ALIGN`, which fixes the ring alignment requirement, and `KVM_S390_VIRTIO_CCW_NOTIFY`, which names a specific notify hypercall/service selector.

## Control flow
The file supplies constants that other code uses when allocating virtio rings or encoding virtio-ccw notifications for KVM on s390.

## Dependencies
It is self-contained.

## Integration points
It integrates with KVM virtio-ccw support, user-space VMMs, and any shared headers that need the same alignment and notify-number contract as the guest/kernel side.

## Risks
The surface is tiny but architectural. A mismatch in ring alignment or notification number would break guest/host coordination even though the header contains only two constants.

## Test/build signals
No tests are embedded here. Inclusion success and correct virtio-ccw guest/host behavior are the practical signals.
