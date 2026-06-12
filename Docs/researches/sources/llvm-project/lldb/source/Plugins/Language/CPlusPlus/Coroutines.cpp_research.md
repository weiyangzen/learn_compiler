# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/Coroutines.cpp

## Purpose
This file implements LLDB formatter support for `std::coroutine_handle<T>` across libc++, libstdc++, and MSVC STL. It summarizes the coroutine frame pointer and synthesizes children for resume/destroy function pointers, the promise pointer, and the coroutine frame pointer.

## Important APIs and Data Structures
Helper functions include `GetCoroFramePtrFromHandle`, `ExtractDestroyFunction`, and `InferArtificialCoroType`. Public formatter APIs are `StdlibCoroutineHandleSummaryProvider`, `StdlibCoroutineHandleSyntheticFrontEnd` methods, and `StdlibCoroutineHandleSyntheticFrontEndCreator`.

The synthetic frontend stores `m_children`, a vector of `ValueObjectSP`s. Children are named `resume`, `destroy`, `promise`, and `coro_frame`. Type inference uses the coroutine handle's template argument, the destroy function's artificial `__promise` variable, and artificial `__coro_frame` variable.

## Control flow
The summary provider reads the handle's single pointer child as a load address; it prints `nullptr` for zero and otherwise prints the frame address. The synthetic frontend updates by clearing children, reading the frame pointer, obtaining target/process/type-system context, extracting the destroy function pointer from the second pointer-sized slot in the frame, inferring promise and frame types, constructing a function pointer type for resume/destroy, and creating child value objects from frame memory addresses.

If promise type is erased to `void`, the implementation tries to infer it from the destroy function's artificial `__promise` variable. If frame type inference fails, it falls back to `void`. Promise and frame are exposed as pointers and are intentionally not auto-dereferenced to avoid recursive formatter cycles.

## Dependencies
The file depends on TypeSystemClang, LLDB function and variable metadata, process memory reads, target address resolution, compiler types, value objects, and LLVM error helpers. It assumes the standard coroutine frame layout starts with resume and destroy function pointers followed by promise storage.

## Integration points
`CPlusPlusLanguage.cpp` registers these providers for libc++ and libstdc++ coroutine handle regexes and common C++ formatter categories. The formatter integrates with LLDB data visualization and symbol/debug-info metadata emitted by Clang for coroutine destroy functions.

## Risks
The implementation assumes `coroutine_handle` has exactly one pointer child and that the coroutine frame layout stores destroy at `frame + pointer_size`. Type inference depends on artificial variables named `__promise` and `__coro_frame`; missing or non-Clang debug info degrades to void pointers. Process reads can fail if the frame pointer is stale or invalid. The code asserts address type is load but also checks it at runtime.

## Test/Build Signals
Build signals include successful compilation with TypeSystemClang and formatter APIs. Tests should cover null and non-null handles, type-erased `coroutine_handle<>`, handles with promise type, missing artificial variables, invalid frame pointers, and synthetic child names/types for resume, destroy, promise, and coro_frame.
