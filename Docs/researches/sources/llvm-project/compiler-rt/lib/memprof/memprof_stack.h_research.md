# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_stack.h

## Purpose
Declares MemProf stack trace helpers and macros for capturing allocation, free, thread, fatal, and current stacks.

## Important APIs/Data Structures
Important declarations include `kDefaultMallocContextSize`, `SetMallocContextSize`, `GetMallocContextSize`, and macros `GET_STACK_TRACE`, `GET_STACK_TRACE_FATAL_HERE`, `GET_STACK_TRACE_THREAD`, `GET_STACK_TRACE_MALLOC`, `GET_STACK_TRACE_FREE`, and `PRINT_CURRENT_STACK`.

## Control Flow
Control flow is macro-driven: interceptors expand the relevant macro, construct a `BufferedStackTrace`, and unwind using the configured maximum depth and fast-unwind flag. Allocator code then stores stack ids in StackDepot.

## Dependencies
Depends on MemProf internal utilities, sanitizer stacktrace, and common flags. It is included by allocator and interceptor sources.

## Integration Points
Integrates allocation/deallocation profiling, thread creation attribution, fatal diagnostics, and raw-profile stack serialization.

## Risks
Risks include macro misuse, excessive stack depth overhead, and inconsistent fast-unwind settings between allocation and diagnostic paths.

## Test/Build Signals
Build signals are all interceptor sources compiling with these macros. Tests should verify captured stack ids for malloc, free, and pthread creation paths.

## Additional Notes
Additional notes: The `GET_STACK_TRACE` macro has a special path for tiny stack depths that records the current and caller PCs without invoking the full unwinder. This matters for low-overhead allocation paths and keeps MemProf internal frames out of allocation stack traces as much as possible.
