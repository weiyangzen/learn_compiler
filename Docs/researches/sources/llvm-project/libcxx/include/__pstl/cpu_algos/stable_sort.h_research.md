# Research: sources/llvm-project/libcxx/include/__pstl/cpu_algos/stable_sort.h

## Purpose
Implements shared CPU logic for PSTL `stable_sort`, delegating parallel scheduling to backend traits while preserving serial fallback.

## Important APIs/Data Structures
Defines `__cpu_parallel_stable_sort<_Backend, _RawExecutionPolicy>`, returning `optional<__empty>`.

## Control Flow
For parallel execution policies, it calls `__cpu_traits<_Backend>::__stable_sort` with the full range, comparator, and a leaf lambda that calls `std::stable_sort`. For non-parallel policies it directly invokes `std::stable_sort`.

## Dependencies
Depends on `std::stable_sort`, execution-policy traits, backend forward declarations, CPU traits, `__empty`, and `optional`.

## Integration Points
Concrete CPU backends inherit this template and decide whether sorting is truly parallel through their traits implementation.

## Risks
This layer does not check iterator category itself, so backend and frontend constraints must ensure random-access use. Comparator exceptions are inside `noexcept` operator context and must be governed by PSTL front-end rules.

## Test/Build Signals
Tests should cover stability with equivalent keys, custom comparators, empty and single-element ranges, policy variants, and backend allocation failure behavior.
