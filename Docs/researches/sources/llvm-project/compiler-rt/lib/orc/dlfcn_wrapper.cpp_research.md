# Research: sources/llvm-project/compiler-rt/lib/orc/dlfcn_wrapper.cpp

## Purpose

`dlfcn_wrapper.cpp` adapts JIT-side dynamic-loading functions into ORC wrapper-function entry points. It lets the controller invoke `dlerror`, `dlopen`, `dlupdate`, and `dlclose` inside the executor using serialized wrapper arguments.

## Important APIs and Data Structures

It declares platform-resolved C functions `__orc_rt_jit_dlerror`, `__orc_rt_jit_dlopen`, `__orc_rt_jit_dlupdate`, and `__orc_rt_jit_dlclose`. Exported wrapper APIs are `__orc_rt_jit_dlerror_wrapper`, `__orc_rt_jit_dlopen_wrapper`, `__orc_rt_jit_dlupdate_wrapper`, and `__orc_rt_jit_dlclose_wrapper`.

## Control Flow

Each wrapper deserializes its SPS argument list, calls the corresponding local JIT dlfcn function, converts pointers to `ExecutorAddr` where needed, serializes the result into an `orc_rt_WrapperFunctionResult`, and releases it to the C ABI caller.

## Dependencies

The file depends on `adt.h`, `common.h`, `wrapper_function_utils.h`, SPS string/address serialization, and the platform-provided `__orc_rt_jit_dl*` aliases selected elsewhere in the runtime build.

## Integration Points

This is a generic wrapper layer above the platform-specific COFF, ELF, or MachO dynamic loader implementation. JIT controllers use these wrappers when they need to remotely open, update, close, or inspect executor-side JITDylibs.

## Risks

The declared `__orc_rt_jit_dl*` symbols must be correctly aliased to the active platform implementation. `dlerror` is converted to `std::string`, so null error pointers would be problematic. Pointer results rely on correct `ExecutorAddr` width and serialization compatibility.

## Test and Build Signals

Build signals are successful linkage with a platform implementation of the `__orc_rt_jit_dl*` functions. Runtime signals include valid serialized results, correct executor handles after `dlopen`, and controller-visible status codes for update/close operations.
