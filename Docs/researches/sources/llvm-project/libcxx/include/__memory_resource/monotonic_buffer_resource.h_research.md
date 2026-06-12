# Research: sources/llvm-project/libcxx/include/__memory_resource/monotonic_buffer_resource.h

## Purpose

Declares `std::pmr::monotonic_buffer_resource`, a memory resource that allocates from an initial buffer and then monotonically from upstream chunks, releasing everything at once.

## Important APIs/data structures

Key APIs are constructors from upstream resource, initial size, or user buffer; destructor; `release`; `upstream_resource`; and virtual overrides `do_allocate`, `do_deallocate`, and `do_is_equal`. Internals include chunk footer and initial-buffer descriptor structures plus chunk-size tracking members.

## Control flow

Allocations first consume the current buffer/chunk with alignment. When space is insufficient, the resource requests a larger chunk from its upstream resource, links it through footer metadata, and serves the request. Individual deallocation is a no-op; `release` walks stored chunks and returns them upstream, then resets initial-buffer state.

## Dependencies

Depends on `memory_resource`, allocation alignment helpers, size types, and PMR ABI availability. Implementations of exported functions live outside this header.

## Integration points

Used by `pmr::polymorphic_allocator` clients that prefer arena-style allocation. It composes with `get_default_resource` or any caller-supplied upstream resource.

## Risks

Chunk alignment, growth policy, and release bookkeeping are correctness-critical. A bad footer layout can leak or corrupt upstream allocations. No-op deallocation is intentional but can surprise code expecting per-object reclamation.

## Test/build signals

Build signals include PMR resource tests and ABI export tests. Runtime signals include initial-buffer use before upstream allocation, correct alignment for over-aligned requests, release returning chunks once, and deallocation not invalidating subsequent monotonic allocations.
