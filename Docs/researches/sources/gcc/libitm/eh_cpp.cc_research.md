# Research: sources/gcc/libitm/eh_cpp.cc

## Purpose
Implements libitm's C++ exception interoperability so transactional aborts can roll back exception allocation and catch-state safely.

## Important APIs/Data Structures
Wraps weak libstdc++ EH hooks such as `__cxa_allocate_exception`, `__cxa_throw`, `__cxa_begin_catch`, `__cxa_end_catch`, `__cxa_tm_cleanup`, and `__cxa_get_globals`. Uses `gtm_thread` fields `cxa_catch_count`, `cxa_uncaught_count_ptr`, `cxa_uncaught_count`, and `eh_in_flight`.

## Control Flow
Allocation wrappers register exception objects with transaction allocation tracking. `begin_catch` discards transactional allocation undo entries and increments catch depth. `revert_cpp_exceptions` cleans unfinished catches and restores uncaught-exception counters on rollback.

## Dependencies
Depends on `libitm_i.h`, transaction allocation tracking, and weak-reference support configured by `HAVE_ELF_STYLE_WEAKREF`.

## Integration Points
Called from compiler-generated TM EH paths and from `gtm_thread` rollback logic. It lets transactions coexist with C++ unwinding without forcing plain C programs to link libstdc++.

## Risks
Correctness depends on EH region nesting assumptions and weak symbol behavior. If the runtime or compiler EH protocol changes, rollback semantics can break subtly.

## Test/Build Signals
No listed dedicated EH test file in this work item. Build-time signal is the weak-reference configuration path and `_ITM_commitTransactionEH` declarations in `libitm.h`.
