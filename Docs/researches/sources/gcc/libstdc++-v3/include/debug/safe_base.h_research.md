# Research: sources/gcc/libstdc++-v3/include/debug/safe_base.h

## Purpose
This header defines the fundamental iterator-tracking substrate used by libstdc++ debug containers and debug iterators. It does not implement any concrete STL container behavior itself; instead it provides the shared attachment, detachment, versioning, and iterator-list bookkeeping that higher-level debug wrappers rely on.

## Important APIs/Data Structures
The central types are `__gnu_debug::_Safe_iterator_base` and `__gnu_debug::_Safe_sequence_base`. `_Safe_iterator_base` stores `_M_sequence`, `_M_version`, and intrusive list links `_M_prior` and `_M_next`. `_Safe_sequence_base` stores separate linked lists for mutable and const iterators as `_M_iterators` and `_M_const_iterators`, plus a monotonically incremented `_M_version`. Public or protected APIs include `_M_attach`, `_M_detach`, `_M_detach_all`, `_M_detach_singular`, `_M_revalidate_singular`, `_M_swap`, `_M_invalidate_all`, `_M_singular`, and `_M_can_compare`. `__check_singular_aux` is a tiny helper used by other debug utilities.

## Control Flow
Iterators attach to sequences during construction or assignment through `_M_attach`, which links the iterator into the correct intrusive list and records the current sequence version. A sequence invalidates all attached iterators cheaply by incrementing `_M_version`; iterators become singular when their cached version no longer matches the sequence version or when `_M_sequence` is null. Destructors detach iterators or detach all iterators from a sequence so ownership lists do not outlive the container. Move and swap operations preserve logical ownership by relinking lists between sequence objects instead of blindly copying pointers.

## Dependencies
The only direct include is `ext/concurrence.h`, which supplies the mutex and scoped-lock primitives used by out-of-line implementations. The API is intentionally low level and non-throwing because every higher-level debug iterator and container depends on its exception-safety guarantees.

## Integration Points
All debug sequence wrappers, node-sequence wrappers, safe containers, safe iterators, and unordered local-iterator infrastructure build on this file. It is the common ABI-like layer that lets `debug/map.h`, `debug/set.h`, `debug/safe_iterator.h`, and unordered debug containers coordinate iterator lifetime and singularity checks consistently.

## Risks
This file is foundational, so bookkeeping errors propagate everywhere. Version wraparound is explicitly guarded by skipping zero, but any missed relink or detach would corrupt iterator lists globally. The code also assumes non-throwing behavior and correct mutex usage; violations there would undermine debug-mode guarantees or create races in multithreaded debug builds.

## Test/Build Signals
The header is small but high impact. Build signals include constexpr-aware branches, ABI-compatibility shims under `!_GLIBCXX_INLINE_VERSION`, and explicit move semantics for C++11 and later. Effective testing needs containers that attach, swap, invalidate, and destroy iterators across const and non-const cases while `_GLIBCXX_DEBUG` is enabled.
