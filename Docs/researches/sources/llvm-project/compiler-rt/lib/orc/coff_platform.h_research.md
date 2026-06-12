# Research: sources/llvm-project/compiler-rt/lib/orc/coff_platform.h

## Purpose

`coff_platform.h` declares the public COFF platform runtime surface used by JITed code and by generic ORC runtime wrappers. It is the small ABI header for COFF dynamic-loading replacements.

## Important APIs and Data Structures

The exported C functions are `__orc_rt_coff_jit_dlerror`, `__orc_rt_coff_jit_dlopen`, `__orc_rt_coff_jit_dlupdate`, `__orc_rt_coff_jit_dlclose`, and `__orc_rt_coff_jit_dlsym`. The `orc_rt::coff::dlopen_mode` enum defines `ORC_RT_RTLD_LAZY`, `ORC_RT_RTLD_NOW`, `ORC_RT_RTLD_LOCAL`, and `ORC_RT_RTLD_GLOBAL`.

## Control Flow

Callers include this header, pass JITDylib names and mode bits to `dlopen`, use the returned header handle for update/close/symbol lookup, and read diagnostics through `dlerror`. The enum values mirror dlfcn-style mode flags but route to the COFF platform runtime implementation.

## Dependencies

The header depends on `common.h` for `ORC_RT_INTERFACE` and shared runtime declarations, and on `executor_address.h` for executor-address types used by related COFF runtime code.

## Integration Points

It is included by `coff_platform.cpp` and by code that needs the COFF JIT dynamic-loader ABI. The symbols are expected to be exported from the ORC runtime library so JITed COFF code can link against them.

## Risks

The header exposes only declarations, so ABI stability is the main concern. Changing names, linkage attributes, or enum values would desynchronize JITed code and the runtime implementation. The mode flags are accepted even though not every flag has meaningful COFF behavior.

## Test and Build Signals

Build signals are successful inclusion from COFF runtime sources and exported C symbols with the expected names. Runtime signals are successful calls through these APIs into `COFFPlatformRuntimeState` and useful error text from `dlerror` after failures.
