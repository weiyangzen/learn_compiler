# Research: sources/gcc/libstdc++-v3/include/debug/safe_iterator.h

## Purpose
This header implements the primary debug iterator wrapper used across libstdc++ debug containers. It wraps an underlying iterator, attaches it to a tracked sequence, validates operations such as dereference, increment, comparison, and random-access movement, and exposes helper hooks for debug range analysis.

## Important APIs/Data Structures
The core template is `__gnu_debug::_Safe_iterator<_Iterator, _Sequence, _Category>`, specialized structurally through inheritance for forward, bidirectional, and random-access iterator categories. It privately inherits the wrapped iterator and publicly inherits `_Safe_iterator_base`. Important members include `base()`, `_M_attach`, `_M_dereferenceable`, `_M_incrementable`, `_M_can_advance`, `_M_valid_range`, `_M_get_sequence`, `_M_get_distance_to`, `_M_get_distance_from_begin`, `_M_is_begin`, `_M_is_end`, and `_M_is_before_begin`. Support types include `_BeforeBeginHelper`, `_Sequence_traits`, `_Unchecked`, and the operand-verification macros used by comparison and distance operators. The header also defines `__valid_range`, `__can_advance`, `__base`, `_Unsafe_type`, and `__unsafe` helpers for the debug framework.

## Control Flow
Construction copies or moves the wrapped iterator and then attaches the safe wrapper to a sequence so versioning and ownership tracking begin immediately. Every mutating iterator operation first checks preconditions unless the code is running in a constant-evaluated context. Dereference checks that the iterator is non-singular and not at end or before-begin. Increment and decrement validate movement, acquire the sequence mutex, and then update the underlying iterator. Random-access operations validate bounds before applying arithmetic. Comparison and distance operators verify both singularity/value-initialization and same-sequence comparability through the macros at the top of the file. Category-specific specializations add decrement and random-access operations while reusing the common safety base.

## Dependencies
Direct includes are `debug/assertions.h`, `debug/macros.h`, `debug/functions.h`, `debug/safe_base.h`, `bits/stl_pair.h`, and `ext/type_traits.h`, with optional `<compare>` support for newer C++ modes. The file ends by including `debug/safe_iterator.tcc`, so substantial algorithmic support lives out of line.

## Integration Points
This is the main iterator wrapper consumed by ordered debug containers and sequence debug containers. It relies on `_Safe_sequence_base` versioning, on helper functions from `debug/functions.h`, and on `stl_iterator.h` adapters for reverse and move iterators. Container wrappers such as `debug/map.h` construct these iterators for every public traversal API.

## Risks
This file concentrates a large amount of policy: category dispatch, constexpr exemptions, mutex locking, and range semantics. A defect here affects many containers at once. The use of intrusive attachment plus private inheritance also makes ABI and lifetime ordering sensitive. Incorrect `before_begin` or random-access distance logic would surface as hard-to-debug false positives or missed validation failures.

## Test/Build Signals
The header shows explicit support for C++20 constexpr constraints, C++20 comparisons, and category-specific behavior. Build signals include the required `.tcc` companion and the use of `_GLIBCXX_DEBUG_VERIFY` throughout. Meaningful tests must cover value-initialized iterators, cross-container comparisons, before-begin aware sequences, random-access arithmetic bounds, and concurrent locking paths.
