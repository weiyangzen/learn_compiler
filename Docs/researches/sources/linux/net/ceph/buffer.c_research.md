# Research: sources/linux/net/ceph/buffer.c

## Purpose
Implements small reference-counted Ceph buffers backed by `kvmalloc()` memory and a decode helper for length-prefixed buffers.

## Important APIs and Data Structures
The file exports `ceph_buffer_new()`, `ceph_buffer_release()`, and `ceph_decode_buffer()`. `struct ceph_buffer` contains a `kref`, allocation length, and an iov-like `vec` with base and length.

## Control Flow
`ceph_buffer_new()` allocates the wrapper, allocates the payload with `kvmalloc()`, initializes the kref and length fields, and returns NULL on allocation failure. `ceph_buffer_release()` is a kref destructor that frees payload and wrapper. `ceph_decode_buffer()` reads a 32-bit length, validates available input, allocates a buffer, and copies decoded bytes into it.

## Dependencies
Uses Ceph debug, Ceph decode helpers, kref semantics from the buffer type, and `kvmalloc()`/`kvfree()` support via libceph headers.

## Integration Points
CephX tickets use `ceph_decode_buffer()` for ticket blobs and hold them via `ceph_buffer` references. Other libceph code can allocate arbitrary buffers with the exported allocator.

## Risks
Callers must pair `ceph_buffer_get()`/`ceph_buffer_put()` with the kref destructor. `ceph_decode_buffer()` trusts the encoded length after bounds checking and can allocate large buffers if upstream protocol permits them.

## Test/Build Signals
Builds with `buffer.o`. Test zero-length and nonzero buffers, truncated encoded input, allocation failure injection, kref release, and ticket-blob decode paths in CephX.
