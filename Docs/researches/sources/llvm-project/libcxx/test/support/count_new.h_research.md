# Research: sources/llvm-project/libcxx/test/support/count_new.h

## Purpose
Installs test-local global `operator new` and `operator delete` replacements that count allocations, deallocations, array operations, aligned operations, requested sizes, alignments, and failure injection.

## Important APIs/data structures
`MemCounter` owns counters for outstanding allocations, calls, aligned calls, array calls, last sizes, and last alignments. It also supports `disable_allocations`, `throw_after`, and many `check*` helpers. `getGlobalMemCounter` returns the singleton, exposed as `globalMemCounter`. `DisableAllocationGuard`, `ConstexprDisableAllocationGuard`, and `RequireAllocationGuard` provide scoped allocation policies.

## Control flow
Global new functions call counter hooks, optionally throw or abort through `throw_bad_alloc_helper`, allocate via `malloc` or platform aligned allocation, and return storage. Delete functions record deallocation before freeing. Guards toggle allocation permissions or assert expected allocation counts in destructors.

## Dependencies
Uses C allocation APIs, `<new>`, assertions, type traits, and `test_macros.h`. Counting is disabled when sanitizer macros are active.

## Integration points
Included by tests that must prove operations allocate, do not allocate, deallocate correctly, or use aligned allocation APIs.

## Risks
This header defines global allocation functions, so it must not be mixed casually with other allocation interposition. Counters are process-global and not thread-safe. Sanitizer builds disable checking, which can hide allocation regressions in those configurations.

## Test/build signals
Runtime assertions report unexpected allocations, leaks, wrong sizes or alignments, disabled-allocation violations, and insufficient required allocations.
