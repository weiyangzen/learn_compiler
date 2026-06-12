# Research: sources/llvm-project/compiler-rt/lib/orc/jit_dispatch.h

## Purpose

`jit_dispatch.h` defines the runtime-side callable object used to send wrapper-function calls back to the JIT controller. It packages a function-tag address with serialized arguments and invokes the weak/imported dispatch hook declared in `common.h`.

## Important APIs and Data Structures

The central API is class `JITDispatch`, constructed from a `const void *FnTag` and invoked via `operator()(const char *ArgData, size_t ArgSize)`. It returns `WrapperFunctionResult`.

## Control Flow

Callers create a `JITDispatch` with an address tag produced by `ORC_RT_JIT_DISPATCH_TAG`. When invoked, the dispatcher verifies weak dispatch symbols on non-Windows targets, returns an out-of-band error if they are absent, or calls `__orc_rt_jit_dispatch(&__orc_rt_jit_dispatch_ctx, FnTag, ArgData, ArgSize)`.

## Dependencies

The header depends on `common.h` for dispatch declarations and compiler macros, plus `wrapper_function_utils.h` for `WrapperFunctionResult`.

## Integration Points

`resolve.cpp`, `reoptimize.cpp`, and platform runtime files use `JITDispatch` to request symbol lookup, dependency information, pushed symbols, or reoptimization from the controller.

## Risks

Dispatch tag identity is pointer-based and must match the controller's routing table. Missing dispatch hooks make callbacks fail at runtime. Windows cannot use the same weak-symbol null checks, so availability is enforced differently there.

## Test and Build Signals

Build signals are successful inclusion wherever wrapper calls are made. Runtime signals include controller callbacks receiving the expected tag and payload, and clear out-of-band errors when dispatch context or function hooks are unavailable.
