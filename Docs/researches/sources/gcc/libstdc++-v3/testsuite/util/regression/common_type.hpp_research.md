# Research: sources/gcc/libstdc++-v3/testsuite/util/regression/common_type.hpp

## Purpose
Aggregates the common PBDS regression-test type lists for associative containers, tries, hash tables, list-update containers, priority queues, and a vector-backed sequence adaptor.

## Important APIs/Data Structures
- `alloc_type` is `throw_allocator_random<basic_type>`, making all generated container families allocator-instrumented.
- `hash` hashes `basic_type` by treating it as base-5 digits.
- `tree_types`, `trie_types`, `hash_types`, and `lu_types` expose typelists `tl_t` and reduced `min_tl_t`.
- `pq_types`, `pq_tl_t`, and `min_pq_tl_t` provide analogous priority-queue type lists.
- `vector_adaptor` extends `std::vector` with PBDS-style metadata such as `container_category` and `get_cmp_fn`.

## Control Flow
- There is no runtime algorithm here; the file mainly computes nested typedefs and typelist concatenations.
- Template specializations for tree and trie types build typelist unions with and without node-update capabilities.
- `vector_adaptor` exposes lightweight constructors and inherited `push_back`/`pop_back` to fit sequence-test expectations.

## Dependencies
- `regression/basic_type.hpp`.
- `common_type/assoc/common_type.hpp` and `common_type/priority_queue/common_type.hpp` for the underlying PBDS type-family builders.
- `<vector>`.

## Integration Points
- Random regression entry points use these typelists with `__gnu_cxx::typelist::apply` to instantiate tests over many container variants.
- `basic_type` and `alloc_type` make the same key/value and allocator semantics consistent across associative and priority-queue tests.
- `vector_adaptor` gives sequence-oriented tests a PBDS-compatible facade over `std::vector`.

## Risks
- The file is mostly type plumbing; mistakes here can multiply across many tests because the same typelist is reused widely.
- `vector_adaptor` declares constructors with unused parameters and leaves `_M_cmp` default-constructed, which is intentional but lightly specified.
- The hash implementation is simplistic and may induce collisions, though that is acceptable for regression coverage.

## Test/Build Signals
- This header's primary signal is compile-time breadth: if a typelist or type alias is wrong, many downstream tests fail to instantiate.
- No runtime checks exist here directly.
- The presence of `min_*` typelists indicates the testsuite supports reduced-coverage modes in addition to full matrix runs.
