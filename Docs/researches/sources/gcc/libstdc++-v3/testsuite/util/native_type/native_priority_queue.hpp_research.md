# Research: sources/gcc/libstdc++-v3/testsuite/util/native_type/native_priority_queue.hpp

## Purpose
This adapter wraps `std::priority_queue` to fit PBDS priority-queue test interfaces, including extra operations like `erase`, `erase_if`, `split`, `modify`, and `join`.

## Important APIs/Data Structures
- `detail::base_seq<Value_Type, Vector, _Alloc>` selects `std::vector` or `std::deque` as the underlying sequence type.
- Tag type `native_pq_tag`.
- `native_priority_queue<Value_Type, Vector, Cmp_Fn, _Alloc>` inherits from `std::priority_queue<...>`.
- Extra APIs: `clear`, `erase`, `erase_if`, `split`, `modify`, `join`, and `get_cmp_fn`.
- Metadata methods `name()` and `desc()` distinguish vector-backed vs deque-backed queues.

## Control Flow
- `erase` pops elements into a temporary queue until the target value reaches the top, removes one match, then rebuilds the queue.
- `erase_if` drains the queue into a temporary queue while counting removed matches.
- `split` partitions elements into `this` and `other` based on a predicate.
- `modify` is implemented as `erase(old)` followed by `push(new)`.
- `join` drains both queues into a vector and reconstructs one queue from the combined range.

## Dependencies
- Includes standard queue/vector/deque headers, PBDS utilities, and `<io/xml.hpp>`.

## Integration Points
- Lets PBDS priority-queue tests compare against a native baseline while still calling a PBDS-like interface.
- Used by priority-queue `string_form` as the native-tagged wrapper.

## Risks
- Most added operations are implemented by full reconstruction, so measured performance does not match specialized PBDS heaps.
- `erase` compares values only through `Cmp_Fn`, so equivalence semantics depend entirely on the comparator.

## Test/Build Signals
- No standalone tests.
- The wrapper's usefulness is validated by generic priority-queue tests and performance runs that instantiate it successfully.
