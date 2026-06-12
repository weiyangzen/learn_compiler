# Research: sources/gcc/libstdc++-v3/include/debug/safe_unordered_base.h

## Purpose
This header extends the generic safe-sequence base layer with unordered-container support for local iterators. It adds the extra intrusive lists and attachment rules needed to track both ordinary iterators and bucket-local iterators for the same container.

## Important APIs/Data Structures
The two central types are `__gnu_debug::_Safe_local_iterator_base` and `__gnu_debug::_Safe_unordered_container_base`. `_Safe_local_iterator_base` derives from `_Safe_iterator_base` and adds `_M_safe_container`, `_M_attach`, `_M_attach_single`, `_M_detach`, and `_M_detach_single` overloads specialized for unordered containers. `_Safe_unordered_container_base` derives from `_Safe_sequence_base` and adds `_M_local_iterators` and `_M_const_local_iterators` intrusive lists, plus `_M_detach_all`, `_M_swap`, `_M_attach_local`, and `_M_detach_local`.

## Control Flow
Local iterators attach through `_Safe_local_iterator_base`, which redirects attachment into the owning `_Safe_unordered_container_base`. The container base maintains four iterator lists in total: mutable and const global iterators from `_Safe_sequence_base`, plus mutable and const local iterators introduced here. Destruction detaches all iterators so both global and bucket-local iterators become singular. Move construction swaps iterator ownership instead of copying it, preserving logical association with the moved container.

## Dependencies
The direct dependency is `debug/safe_base.h`, which provides shared iterator versioning and the ordinary iterator lists. No other functional headers are included here because this file’s job is storage and ownership bookkeeping, not validation algorithms.

## Integration Points
`safe_local_iterator.h` uses `_Safe_local_iterator_base` as its attachment substrate, and `safe_unordered_container.h` uses `_Safe_unordered_container_base` as the container-side tracking layer. Any debug unordered container in libstdc++ depends on this file to keep normal iterators and local iterators synchronized during invalidation and swap.

## Risks
Maintaining four intrusive lists instead of two increases bookkeeping complexity and the chance of detach bugs. If local iterators are not swapped or detached consistently with ordinary iterators, bucket-local traversal can silently reference the wrong container after move or destruction. The ABI-compatibility overloads under `!_GLIBCXX_INLINE_VERSION` also widen the maintenance surface.

## Test/Build Signals
The file includes explicit move support, destructor-based detachment, and ABI-compatibility shims. Tests should exercise destruction, move, and swap of unordered containers with both normal iterators and local iterators outstanding. Because this file is purely infrastructural, failures typically surface through higher-level debug unordered container tests rather than standalone unit behavior.
