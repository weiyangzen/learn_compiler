# Research: sources/llvm-project/compiler-rt/lib/orc/reoptimize.cpp

## Purpose

`reoptimize.cpp` exposes a runtime hook that JITed code can call to request reoptimization from the ORC controller. It packages a module/unit identifier and current version into a wrapper call.

## Important APIs and Data Structures

It defines the dispatch tag `__orc_rt_reoptimize_tag` and exports `__orc_rt_reoptimize(uint64_t MUID, uint32_t CurVersion)`.

## Control Flow

When JITed code calls `__orc_rt_reoptimize`, the function sends `(MUID, CurVersion)` through `WrapperFunction<void(uint64_t,uint32_t)>::call` using `JITDispatch`. If dispatch fails, it logs the stringified error and returns.

## Dependencies

The file depends on `jit_dispatch.h`, `wrapper_function_utils.h`, the common dispatch context/function from `common.h`, and runtime error logging.

## Integration Points

This hook is an executor-to-controller callback point for adaptive or tiered JIT workflows. The controller must register behavior for `__orc_rt_reoptimize_tag`.

## Risks

Failure is logged but does not abort, even though the comment notes the JITed code may no longer be in a guaranteed consistent state. Missing dispatch hooks or an unrecognized tag prevent reoptimization. The ABI is fixed to a 64-bit MUID and 32-bit version.

## Test and Build Signals

Build signals include exported hook and tag definitions. Runtime signals include controller receipt of reoptimization requests and logged errors when dispatch fails.
