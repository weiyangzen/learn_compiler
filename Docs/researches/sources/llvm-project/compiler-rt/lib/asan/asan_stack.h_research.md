# Research: sources/llvm-project/compiler-rt/lib/asan/asan_stack.h

## Purpose
`asan_stack.h` declares ASan stack trace configuration and defines stack-capture macros used throughout the runtime to collect diagnostic call stacks close to user-facing interception points.

## Important APIs/Data Structures
- `kDefaultMallocContextSize` defaults allocation/free stack depth to 30.
- `SetMallocContextSize()` and `GetMallocContextSize()` configure allocation stack depth.
- Macros include `GET_STACK_TRACE`, `GET_STACK_TRACE_FATAL`, `GET_STACK_TRACE_FATAL_HERE`, `GET_STACK_TRACE_THREAD`, `GET_STACK_TRACE_MALLOC`, `GET_STACK_TRACE_FREE`, and `PRINT_CURRENT_STACK()`.

## Control Flow
Callers expand macros at the point where stack context is needed. Small requested stack depths are filled manually with current/caller PCs to avoid full unwinding; larger depths call `BufferedStackTrace::Unwind()`. Malloc/free macros use common sanitizer flags to choose fast unwinding.

## Dependencies
The header depends on ASan flags/thread APIs and sanitizer common flags/stacktrace definitions.

## Integration Points
- Allocation interceptors, C++ new/delete replacements, report helpers, thread creation, poisoning history, and diagnostics use these macros.
- `asan_stack.cpp` provides the unwind implementation that these macros invoke for larger stacks.

## Risks
- Stack traces should be captured as early as possible; moving macro use deeper into ASan internals pollutes user diagnostics.
- Macros allocate a local `BufferedStackTrace` named `stack`, so callers must avoid name collisions and respect macro scoping.

## Test/Build Signals
- Allocation/free diagnostics should point to user call sites rather than ASan internals.
- Tests should validate small-depth traces and normal unwound traces.
- Flag combinations for `fast_unwind_on_malloc` and `fast_unwind_on_fatal` should alter capture mode as expected.
