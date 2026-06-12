# Research: sources/gcc/libstdc++-v3/include/pstl/execution_impl.h

## Purpose

`execution_impl.h` turns the abstract execution policies from `execution_defs.h` into concrete internal dispatch tags. Its job is to decide, from the combination of policy type and iterator category, whether an algorithm should run as serial-only, serial-with-vectorization, parallel-without-vectorization, or parallel-with-vectorization, and which backend family the parallel path should use.

## Important APIs/Data Structures

- `__are_random_access_iterators<_IteratorTypes...>` is the central compile-time predicate. In concepts-enabled builds it uses a custom `__is_random_access_iter` concept plus a fold expression; otherwise it falls back to `std::__and_` over iterator-category checks.
- Backend tag marker structs:
  - `__serial_backend_tag`
  - `__tbb_backend_tag`
  - `__openmp_backend_tag`
- `__par_backend_tag` aliases one of those backend markers according to build macros:
  - `_PSTL_PAR_BACKEND_TBB`
  - `_PSTL_PAR_BACKEND_OPENMP`
  - `_PSTL_PAR_BACKEND_SERIAL`
- `__serial_tag<_IsVector>` stores `using __is_vector = _IsVector;`.
- `__parallel_tag<_IsVector>` stores both `using __is_vector = _IsVector;` and `using __backend_tag = __par_backend_tag;`.
- `__tag_type<_IsVector, _IteratorTypes...>` chooses `__parallel_tag<_IsVector>` only when all iterators are random access; otherwise it degrades to `__serial_tag<_IsVector>`.
- `__select_backend(...)` overloads map each public execution policy to one of those tags.

## Control Flow

- All logic is compile-time dispatch, with the one hard build-time failure being `#error "A parallel backend must be specified";` when no backend macro is selected.
- Policy-to-tag mapping:
  - `sequenced_policy` always yields `__serial_tag<std::false_type>`.
  - `unsequenced_policy` always yields `__serial_tag<__are_random_access_iterators<...>>`, meaning vectorization is allowed only if the iterators support it, but no parallel backend is used.
  - `parallel_policy` yields `__tag_type<std::false_type, ...>`, so it becomes truly parallel only for all-random-access inputs and otherwise degrades to serial execution.
  - `parallel_unsequenced_policy` yields `__tag_type<__are_random_access_iterators<...>, ...>`, enabling both parallelism and vectorization only when iterator categories allow it.
- This is the key downgrading layer in the PSTL design: policy intent alone is insufficient; iterator capabilities determine whether a parallel tag is even legal.

## Dependencies

- Includes `<iterator>`, `<type_traits>`, and `execution_defs.h`.
- Uses libstdc++ iterator internals such as `std::__iter_category_t` and, in newer configurations, standard iterator concepts.
- Depends on backend-selection macros defined externally by the build.

## Integration Points

- `algorithm_impl.h` consumes `__serial_tag`, `__parallel_tag`, `__tag_type`, and the `__backend_tag` nested alias to select its execution path.
- The public PSTL overload definitions, outside this subset, typically call `__select_backend(policy, iterators...)` before invoking an internal `__pattern_*` implementation.
- Backend abstraction is intentionally indirect: algorithm code never checks TBB or OpenMP macros itself; it receives a tag from this header and forwards it into `__par_backend` operations.

## Risks

- Parallel STL behavior depends strongly on iterator categories. Users can request `par` or `par_unseq`, but non-random-access iterators will silently downgrade to serial tags.
- The header assumes exactly one backend-selection macro is configured. Misconfiguration becomes a hard compile error rather than a soft fallback.
- Because backend selection is type-level, debugging performance surprises can be non-obvious unless one inspects iterator types and preprocessor configuration together.

## Test/Build Signals

- A successful build with this header proves that one parallel backend macro was defined and that the iterator-category machinery is available for the target compiler mode.
- The dual concepts/non-concepts implementation indicates this header is designed to straddle multiple language/library configurations.
- If PSTL algorithms unexpectedly stop parallelizing, the generated tag type from `__select_backend` is a primary diagnostic signal.
