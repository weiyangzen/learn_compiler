# Research: sources/llvm-project/libcxx/include/__memory/unique_temporary_buffer.h

## Purpose

Defines a libc++ internal unique-owner wrapper for raw temporary buffers used to implement deprecated temporary-buffer APIs safely.

## Important APIs/data structures

The file defines `__temporary_buffer_deleter<T>` storing `__count_`, the alias `__unique_temporary_buffer<T>`, and `__allocate_unique_temporary_buffer<T>(ptrdiff_t)`. The deleter destroys no elements; it releases raw allocation with `::operator delete` using the requested size when sized deallocation is enabled.

## Control flow

Allocation rejects non-positive or overflowing counts by returning an empty owner. Otherwise it repeatedly attempts allocation for the requested count, reducing the count on `bad_alloc` until allocation succeeds or reaches zero. The returned `unique_ptr` owns the raw uninitialized buffer and carries the actual count in its deleter.

## Dependencies

Depends on allocation limits, `bad_alloc`, `unique_ptr`, sized deallocation macros, and raw global `operator new/delete`.

## Integration points

Used by `temporary_buffer.h` to expose raw legacy ownership while preserving exception-safe cleanup internally until ownership is released to the caller.

## Risks

The helper manages uninitialized storage, so callers must not assume constructed objects. Count overflow, mismatched sized delete, and allocation-retry behavior are the main correctness risks.

## Test/build signals

Build signals include temporary-buffer compatibility tests and sized/unsized deallocation configurations. Runtime signals are empty results for invalid counts, successful smaller allocation fallback under allocation pressure, and leak-free cleanup when the unique owner is destroyed.
