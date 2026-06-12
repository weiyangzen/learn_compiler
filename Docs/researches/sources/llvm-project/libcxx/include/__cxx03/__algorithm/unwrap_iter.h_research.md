# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/unwrap_iter.h

## Purpose
`unwrap_iter.h` provides libc++ internals for replacing contiguous iterator wrappers with raw addresses and then rewrapping results back to original iterator types.

## Important APIs/Data Structures
The central structure is `__unwrap_iter_impl<_Iter, is_contiguous>`, with `__unwrap` and `__rewrap` operations. Free helpers `__unwrap_iter(iter)` and `__rewrap_iter(orig, iter)` expose the behavior to algorithms.

## Control Flow
The default implementation returns iterators unchanged. For contiguous iterators, `__unwrap` calls `std::__to_address`, and `__rewrap` computes an offset from the original iterator's address to reconstruct the corresponding wrapped iterator.

## Dependencies
It depends on config macros, iterator traits including contiguous-iterator detection, pointer traits and `__to_address`, `enable_if`, copy constructibility, `declval`, and move utilities.

## Integration Points
Algorithms such as copy/fill/search can use this helper to reduce template instantiations and enable pointer-optimized loops while still returning the user-facing iterator type.

## Risks
The comments call out hardening concerns: unwrapping bounded or hardened iterators to raw pointers can bypass checks if used incorrectly. Rewrapping assumes pointer offsets map cleanly back to the original iterator.

## Test/Build Signals
Build signals include SFINAE selecting only copy-constructible iterators. Test signals include unchanged behavior for non-contiguous iterators, raw pointer fast paths for contiguous iterators, and correct returned iterator reconstruction after pointer-based algorithms.
