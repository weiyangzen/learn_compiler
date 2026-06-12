# Research: sources/llvm-project/libcxx/include/__pstl/backends/default.h

## Purpose
Implements an incomplete default PSTL backend that derives many algorithms from a smaller basis supplied by another backend. It reduces the implementation burden for serial, std-thread, or libdispatch backends.

## Important APIs/Data Structures
Specializes default-tag algorithm structs including `__find`, `__find_if_not`, `__any_of`, `__all_of`, `__none_of`, `__is_partitioned`, `__for_each_n`, `__fill`, `__fill_n`, `__replace`, `__replace_if`, `__generate`, `__generate_n`, `__sort`, `__count_if`, `__count`, `__equal`, `__reduce`, `__is_sorted`, `__copy`, `__move`, and `__rotate_copy`.

## Control Flow
Each specialization dispatches to a lower-level algorithm using `__dispatch<..., __current_configuration, _ExecutionPolicy>`. Random-access iterators are used for parallel-capable paths; non-random access often falls back to serial standard algorithms to avoid extra passes.

## Dependencies
Depends on standard algorithm/numeric headers, iterator traits/concepts, `dispatch.h`, `backend_fwd.h`, functional helpers, `optional`, and `__empty`.

## Integration Points
Sits after the concrete backend in the configuration stack, filling missing algorithms when the selected backend only implements the computational basis.

## Risks
The source contains a duplicated `template <class _ExecutionPolicy>` before `__generate`, which is a compile-risk signal. Recursive dispatch must avoid selecting the same unavailable algorithm forever. Non-random-access fallbacks change performance characteristics.

## Test/Build Signals
Needs compile and behavioral tests for all derived algorithms under every configured backend, especially `generate`, iterator category fallbacks, and `nullopt` propagation.
