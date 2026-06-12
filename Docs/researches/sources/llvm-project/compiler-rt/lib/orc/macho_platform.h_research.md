# Research: sources/llvm-project/compiler-rt/lib/orc/macho_platform.h

## Purpose

`macho_platform.h` declares the public Darwin/MachO ORC platform ABI. It exposes JITed-code replacements for `__cxa_atexit`, `__cxa_finalize`, and dlfcn-style operations.

## Important APIs and Data Structures

The exported C APIs are `__orc_rt_macho_cxa_atexit`, `__orc_rt_macho_cxa_finalize`, `__orc_rt_macho_jit_dlerror`, `__orc_rt_macho_jit_dlopen`, `__orc_rt_macho_jit_dlupdate`, `__orc_rt_macho_jit_dlclose`, and `__orc_rt_macho_jit_dlsym`. The `orc_rt::macho::dlopen_mode` enum defines `ORC_RT_RTLD_LAZY`, `ORC_RT_RTLD_NOW`, `ORC_RT_RTLD_LOCAL`, and `ORC_RT_RTLD_GLOBAL`.

## Control Flow

JITed MachO code registers finalizers through the cxa APIs and performs JITDylib loading/symbol lookup through the dlfcn replacement APIs. Mode bits are passed through to the MachO platform runtime implementation.

## Dependencies

The header depends on `common.h` for exported C linkage and `executor_address.h` for shared runtime address types used by related implementation code.

## Integration Points

It is included by `macho_platform.cpp` and any MachO ORC runtime consumer that needs the exported ABI declarations. Generic wrapper aliases can target these functions for Darwin builds.

## Risks

The declarations form an ABI contract with JITed code. Changing symbol names, visibility, or mode values would break generated code or controller assumptions. Header declarations do not expose all implementation-side registration wrappers, so callers must use the proper generated wrapper protocol for metadata.

## Test and Build Signals

Build signals are visible exported symbols from the MachO runtime. Runtime signals include JITed finalizers being recorded and dyld-like calls entering `MachOPlatformRuntimeState`.
