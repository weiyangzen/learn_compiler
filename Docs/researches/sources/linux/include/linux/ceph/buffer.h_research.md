# Research: sources/linux/include/linux/ceph/buffer.h

## Purpose
Defines a simple reference-counted Ceph buffer abstraction that uses kmalloc or vmalloc depending on allocation size.

## Important APIs/Data Structures
`struct ceph_buffer` contains a kref, `struct kvec` view, and allocation length. APIs include `ceph_buffer_new()`, `ceph_buffer_release()`, `ceph_buffer_get()`, `ceph_buffer_put()`, and `ceph_decode_buffer()`.

## Control Flow
Callers allocate buffers, increment references with get, decrement with put, and release through the kref callback when the last reference drops. Decode helpers parse a buffer from an encoded input range.

## Dependencies
Includes kref, memory allocation, vmalloc, types, and uio headers.

## Integration Points
Used by Ceph protocol encoding/decoding, authentication, monitor/client messaging, and any Ceph code needing shared owned byte buffers.

## Risks
`ceph_buffer_get()` assumes a non-NULL buffer. Callers must balance references and honor `alloc_len` versus `vec.iov_len`.

## Test/Build Signals
Tests should cover small and large allocations, reference lifetime, NULL-safe put, decode boundary failures, and vmalloc-backed cleanup.
