# Research: sources/llvm-project/libcxx/include/__cxx03/__memory/align.h

## Purpose
Declares libc++'s exported C++03 `std::align` implementation for adjusting a pointer and available space to satisfy an alignment and size requirement.

## Important APIs/Data Structures
`void* align(size_t align, size_t size, void*& ptr, size_t& space)` is the sole API. It returns the aligned pointer on success and updates `ptr`/`space`, or returns null without usable adjustment when the buffer cannot fit.

## Control Flow
This header only declares the exported function; the out-of-line implementation computes padding from the input pointer, verifies enough `space` remains for `size`, then mutates the caller's pointer and space references.

## Dependencies
Depends on `__config` for ABI annotations and `cstddef` for `size_t`; the definition is supplied elsewhere in libc++.

## Integration Points
Used by `<memory>` clients and allocator utilities that need the standard alignment helper while keeping ABI-bearing implementation out of the header.

## Risks
The public contract is mutation-heavy: incorrect padding or insufficient-space handling can corrupt allocator state. Alignment values are caller-provided and must be power-of-two-compatible per standard expectations.

## Test/Build Signals
Build signals are symbol availability for `std::align`. Test signals include already aligned pointers, required padding, insufficient space, exact-fit buffers, over-aligned values, and unchanged state on failure.
