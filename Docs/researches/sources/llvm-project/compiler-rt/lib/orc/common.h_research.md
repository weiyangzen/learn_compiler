# Research: sources/llvm-project/compiler-rt/lib/orc/common.h

## Purpose

`common.h` centralizes the ORC runtime's common C ABI declarations. It defines JIT dispatch tagging, the opaque dispatch context type, error logging entry point, and weak/imported hooks used by runtime code to call back into the JIT controller.

## Important APIs and Data Structures

Key declarations are `ORC_RT_JIT_DISPATCH_TAG`, `struct __orc_rt_Opaque`, `__orc_rt_log_error`, weak/imported `__orc_rt_jit_dispatch_ctx`, and weak/imported `__orc_rt_jit_dispatch`. The dispatch function uses `orc_rt_WrapperFunctionResult` from the C API to exchange serialized wrapper-function payloads.

## Control Flow

Runtime components define a tag object for each controller callback. `JITDispatch` later passes the dispatch context, tag address, serialized argument bytes, and size to `__orc_rt_jit_dispatch`. Errors can be surfaced through `__orc_rt_log_error` without requiring C++ exception support.

## Dependencies

The header depends on `compiler.h` for platform linkage/visibility attributes and `orc_rt/c_api.h` for wrapper-function result storage. It also uses `<type_traits>` for shared support types brought in by runtime headers.

## Integration Points

This is included by platform headers, dispatch helpers, and wrappers that need to communicate with the JIT process. Executors or JIT-injected definitions must provide the dispatch context and dispatch function when runtime callbacks are required.

## Risks

Weak-import handling differs by platform; missing dispatch symbols are expected on some configurations but fatal for callbacks that require them. Tag identity is address-based, so duplicate or hidden tag definitions can break routing. `__orc_rt_log_error` must be supplied by the runtime or test harness.

## Test and Build Signals

Build signals are successful C/C++ linkage of exported runtime symbols and no unresolved strong dispatch references in configurations that rely on weak imports. Runtime signals include wrapper calls reaching the controller and error messages being logged through the configured logging function.
