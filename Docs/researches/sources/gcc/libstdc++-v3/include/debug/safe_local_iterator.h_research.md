# Research: sources/gcc/libstdc++-v3/include/debug/safe_local_iterator.h

## Purpose
This header defines the debug wrapper for unordered-container local iterators, i.e. iterators constrained to a single bucket. It extends the general safe-iterator idea with bucket-awareness so comparisons and range checks can reject iterators that come from different buckets even when they refer to the same unordered container.

## Important APIs/Data Structures
The main template is `__gnu_debug::_Safe_local_iterator<_Iterator, _UContainer>`, which privately inherits the underlying local iterator and publicly inherits `_Safe_local_iterator_base`. Important methods are `base()`, `bucket()`, `_M_attach`, `_M_dereferenceable`, `_M_incrementable`, `_M_valid_range`, `_M_get_distance_to`, `_M_get_ucontainer`, `_M_is_begin`, `_M_is_end`, and `_M_in_same_bucket`. The header also defines comparison operators and `__valid_range` / `__unsafe` helpers specialized for local iterators. The `_GLIBCXX_DEBUG_VERIFY_OPERANDS` macro here is tailored to local-iterator semantics by adding a same-bucket check on top of singularity and same-container checks.

## Control Flow
Construction attaches the iterator to the owning unordered container through the local-iterator base. Copy and move assignment either update the iterator in place when the source shares the same sequence or detach and reattach otherwise. Dereference and increment operations validate that the iterator is non-singular and not equal to the bucket-local end. Equality and inequality comparisons run the macro checks, enforcing both same-container and same-bucket constraints before delegating to the wrapped iterator comparison. Range validation and distance computation are delegated to out-of-line `.tcc` code.

## Dependencies
The only direct include is `debug/safe_unordered_base.h`, which supplies the local-iterator attachment substrate. Through that dependency it also relies on the general safe iterator base, mutex handling, and debug messages. The header ends with `debug/safe_local_iterator.tcc`, which supplies the nontrivial algorithms.

## Integration Points
This file is the local-iterator counterpart to `safe_iterator.h` and is meant to be used by debug unordered containers built on `safe_unordered_container.h`. It depends on the owning container exposing `_M_base().begin(bucket)` and `_M_base().end(bucket)` and on local iterators carrying a bucket identifier via `_M_get_bucket()`.

## Risks
Bucket identity is the distinguishing invariant here. If the wrapper’s idea of bucket membership diverges from the base iterator’s behavior, valid local comparisons could fail or invalid ones could pass. Rehashing behavior in unordered containers is also inherently dangerous because it can invalidate both normal and local iterators at once.

## Test/Build Signals
The file is header-driven and relies on `safe_local_iterator.tcc` for completion. Visible debug checks show intended test coverage around singular iterators, value-initialized iterators, same-container comparison, and same-bucket comparison. Good tests would include rehash-triggered invalidation, comparisons across buckets, and copy/move behavior for local iterators.
