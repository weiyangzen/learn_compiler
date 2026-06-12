# Research: sources/llvm-project/compiler-rt/lib/asan/asan_new_delete.cpp

## Purpose
Provides ASan replacements/interceptors for C++ `operator new`, `operator new[]`, `operator delete`, and `operator delete[]`, including nothrow, sized, and aligned forms. It routes C++ allocation APIs through the ASan allocator so heap metadata, redzones, quarantine, and mismatch diagnostics work for C++ code.

## Important APIs/Data Structures
The file defines fake `std::nothrow_t` and `std::align_val_t` declarations to avoid including `<new>`. Allocation macros call `asan_new`, `asan_new_array`, `asan_new_aligned`, and array-aligned variants. Deallocation macros call `asan_delete`, `asan_delete_array`, sized, aligned, and sized-aligned variants.

## Control Flow
Each operator captures an allocation or free stack with `GET_STACK_TRACE_MALLOC` or `GET_STACK_TRACE_FREE`, then delegates to the ASan allocator. Throwing `new` forms report OOM through `ReportOutOfMemory`; nothrow forms return null. Apple builds intercept mangled operator names instead of defining operators directly.

## Dependencies
Depends on `asan_allocator.h`, `asan_report.h`, `asan_stack.h`, and interception support. Windows MSVC builds use linker export pragmas for decorated C++ operator names.

## Integration Points
This file is the C++ language allocation boundary into ASan. It feeds stack traces into allocator metadata and report generation, and it participates in platform-specific symbol interposition for Apple and Windows.

## Risks
Operator ABI coverage is platform-sensitive. Missing a sized or aligned overload can bypass mismatch detection. The TODO notes that throwing forms currently report/die on OOM rather than throwing `std::bad_alloc`.

## Test/Build Signals
Tests should cover normal, array, nothrow, sized delete, aligned allocation, and Apple/Windows symbol interception paths. Build signals include MSVC decorated export correctness and Apple mangled interceptor availability.
