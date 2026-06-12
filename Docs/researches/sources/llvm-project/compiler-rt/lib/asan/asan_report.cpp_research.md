# Research: sources/llvm-project/compiler-rt/lib/asan/asan_report.cpp

## Purpose
`asan_report.cpp` implements ASan error-report orchestration and public report-query interfaces. It serializes diagnostics, records current error state, formats many specific error kinds through `asan_errors`, supports callbacks/logging, suppresses duplicate recoverable reports, and implements invalid pointer pair checking.

## Important APIs/Data Structures
- `ScopedInErrorReport` owns report lifetime: lock acquisition, current `ErrorDescription`, printing, callbacks, stats, abort message setup, and fatal termination.
- `error_message_buffer` accumulates text emitted through the sanitizer report callback.
- `AsanBuggyPcPool` suppresses duplicate recover-mode reports by program counter.
- `StackVarDescr` parsing is implemented by `ParseFrameDescription()`.
- Report entry points include `ReportGenericError()`, `ReportDeadlySignal()`, allocation/deallocation mismatch reports, container annotation parameter reports, ODR reports, and string-function reports.
- Public interfaces include `__asan_report_error()`, `__asan_describe_address()`, `__asan_get_report_*()`, `__sanitizer_ptr_sub()`, and `__sanitizer_ptr_cmp()`.

## Control Flow
Specific report helpers construct an `Error*` object with the current thread id and relevant stack/address data, then pass it to `ScopedInErrorReport::ReportError()`. The scoped destructor prints the current error, describes the current thread, optionally prints stats and maps, copies/logs the buffered report, invokes the user callback, and either clears state for recoverable mode or aborts. Generic instrumentation reports enter through `ReportGenericError()` or `__asan_report_error()`, with duplicate PC suppression for nonfatal mode.

## Dependencies
The file depends on ASan address descriptions, error classes, flags, mapping, scariness scoring, stack/thread APIs, LSan module-list refresh, StackDepot, sanitizer symbolizer, report decorators, placement new, and common sanitizer report/log facilities.

## Integration Points
- Instrumentation callbacks from `asan_rtl.cpp` call `ReportGenericError()`.
- Allocator and poisoning code call the specific allocation, free, OOM, and bad-container-annotation report functions.
- External users and debuggers query current report fields through `__asan_get_report_*`.
- Pointer comparison/subtraction instrumentation calls `__sanitizer_ptr_cmp()` and `__sanitizer_ptr_sub()`.

## Risks
- Report-time lock ordering is delicate; the constructor refreshes module lists before locking the thread registry to avoid LSan/libdl deadlocks.
- Current error state is global and only one error may be active per scoped report.
- Recoverable duplicate suppression has a fixed 25-entry PC pool and calls `Die()` if exhausted.
- Invalid pointer pair classification uses heuristics across stack, heap, globals, and poisoned ranges; unknown addresses are treated conservatively.

## Test/Build Signals
- Tests should cover fatal and recoverable generic reports, callbacks, report field accessors, duplicate-PC suppression, pointer pair checking, and every allocation/deallocation error helper.
- LSan-enabled Linux/NetBSD builds should exercise report generation while module loading and thread locks are active.
- Runtime output should include properly delimited reports, scariness descriptions from error objects, stats when requested, and user callback invocation.
