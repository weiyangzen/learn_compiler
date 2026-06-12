# Research: sources/llvm-project/libcxxabi/src/cxa_virtual.cpp

## Purpose

`cxa_virtual.cpp` provides ABI hooks for invalid virtual dispatch: calls to pure virtual functions and deleted virtual functions. These paths indicate undefined or invalid program behavior, so the implementation reports a fatal diagnostic and does not return.

## Important APIs/Data Structures

- `__cxa_pure_virtual()`: exported noreturn function called when a pure virtual function dispatch reaches the runtime hook.
- `__cxa_deleted_virtual()`: exported noreturn function called when dispatch targets a deleted virtual function hook.
- `_LIBCXXABI_FUNC_VIS` and `_LIBCXXABI_NORETURN`: visibility and noreturn annotations from `cxxabi.h`.

There are no local data structures in this file.

## Control Flow

Both exported functions are `extern "C"` and live in namespace `__cxxabiv1`. Each immediately calls `__abort_message` with a fixed diagnostic string and never returns.

There is no recovery path, no state mutation, and no platform-specific branch in this file.

## Dependencies

- `cxxabi.h` supplies ABI declarations and annotation macros.
- `abort_message.h` supplies `__abort_message`.

## Integration Points

Compiler-generated vtables can contain references to these hooks for pure or deleted virtual functions. If dynamic dispatch reaches one of those slots, control transfers to this runtime file.

The functions integrate with libc++abi's abort-message facility so diagnostics are consistent with other fatal ABI violations.

## Risks

- These functions intentionally terminate the process; any caller reaching them has already entered invalid C++ behavior.
- Diagnostic strings are part of observable crash output, so changes can affect tests or tooling that match runtime abort messages.
- Because these symbols are ABI-facing, visibility and exact C names must remain stable.

## Test/Build Signals

Build tests should confirm that `__cxa_pure_virtual` and `__cxa_deleted_virtual` are exported with the expected names and noreturn annotations.

Runtime tests can intentionally trigger pure or deleted virtual dispatch and verify that the process aborts with the corresponding message. Such tests must run as death tests because successful execution is not expected.
