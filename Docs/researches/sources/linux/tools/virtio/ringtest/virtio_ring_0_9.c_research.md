# Research: sources/linux/tools/virtio/ringtest/virtio_ring_0_9.c

## Purpose
Ringtest backend using legacy virtio 0.9-style vring structures and notification logic.

## Important APIs/data structures
Implements `main.h` backend functions using `struct vring`, descriptor tables, available/used rings, and feature-condition paths.

Observed top-level signals: `#define _GNU_SOURCE`, `#define HOST_GUEST_PADDING 0x80`, `void alloc_ring(void)`, `int add_inbuf(unsigned len, void *buf, void *datap)`, `bool used_empty()`, `void disable_call()`, `bool enable_call()`, `void kick_available(void)`, `void disable_kick()`, `bool enable_kick()`.

## Control flow
Allocation initializes a vring, the guest publishes descriptors to avail, the host consumes descriptors and publishes used entries, and notification helpers model virtqueue event suppression.

## Dependencies
Includes `main.h` and Linux `virtio_ring.h` UAPI definitions plus libc helpers.

## Integration points
Provides the main virtio-ring comparison backend for ringtest; other files include it with feature macros.

## Risks
Feature macros such as polling/in-order alter compiled behavior, so comparisons must record the built variant. Memory ordering remains central to correctness.

## Test/build signals
Build the base and feature variants, then run exchange tests to detect descriptor leaks or missed notifications.
