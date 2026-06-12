# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_new_delete.cpp

## Purpose
This file defines ThreadSanitizer intercepting implementations for C++ global `operator new`, `operator new[]`, and all matching `operator delete` variants that appear in the file. Its job is to route user allocations through TSan's allocator hooks so heap blocks receive TSan metadata, allocation stacks, free events, and out-of-memory reporting while preserving ABI-visible operator signatures.

## Important APIs/Data Structures
The main implementation units are the `OPERATOR_NEW_BODY`, `OPERATOR_NEW_BODY_ALIGN`, and `OPERATOR_DELETE_BODY` macros. They call `user_alloc`, `user_memalign`, and `user_free` with the current `ThreadState *thr` and program counter from `SCOPED_INTERCEPTOR_RAW`. Allocation paths invoke `invoke_malloc_hook`; delete paths invoke `invoke_free_hook`. The file locally declares minimal `std::nothrow_t` and `std::align_val_t` forms so it can define the C++ ABI operators without pulling in the C++ runtime.

## Control Flow
Each `new` overload first checks `in_symbolizer()` and uses `InternalAlloc` if the symbolizer is active. Otherwise it enters a raw interceptor scope, allocates memory, reports fatal OOM for throwing overloads via `GET_STACK_TRACE_FATAL` and `ReportOutOfMemory`, runs the malloc hook, and returns the pointer. Each `delete` overload returns immediately for null, frees through `InternalFree` in the symbolizer path, otherwise invokes the free hook, enters a raw interceptor scope, and calls `user_free`.

## Dependencies
The file depends on interception declarations, sanitizer allocator/reporting helpers, `tsan_interceptors.h`, and `tsan_rtl.h`. It depends on TSan runtime state made available by interceptor scopes rather than constructing thread state itself.

## Integration Points
These operators are ABI entry points that replace or interpose C++ allocation functions. They integrate with TSan heap tracking through `user_alloc`/`user_memalign`/`user_free`, with sanitizer malloc/free hooks, and with the symbolizer-safe internal allocator path.

## Risks
The macros ignore sized-delete `size` and aligned-delete `align` parameters on free, relying on `user_free` metadata. A mismatch with platform C++ ABI manglings would break interception. The TODO notes throwing overloads currently die on OOM instead of throwing `std::bad_alloc`.

## Test/Build Signals
Build coverage needs C++ ABI overload resolution for normal, array, nothrow, aligned, sized, and aligned-sized operators. Runtime signals include heap race/use-after-free reports preserving allocation/free stacks and no reentrant allocator interception while symbolizing.
