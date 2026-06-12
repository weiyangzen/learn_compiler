# Research: sources/llvm-project/compiler-rt/lib/orc/elfnix_platform.h

## Purpose

`elfnix_platform.h` declares the ELF/Unix ORC platform ABI and shared serialization types. It exposes JITed-code replacements for atexit/finalize and dlfcn operations plus the metadata shape used to register per-object platform sections.

## Important APIs and Data Structures

Exported C APIs are `__orc_rt_elfnix_cxa_atexit`, `__orc_rt_elfnix_atexit`, `__orc_rt_elfnix_cxa_finalize`, `__orc_rt_elfnix_jit_dlerror`, `__orc_rt_elfnix_jit_dlopen`, `__orc_rt_elfnix_jit_dlupdate`, `__orc_rt_elfnix_jit_dlclose`, and `__orc_rt_elfnix_jit_dlsym`. Data types include `ELFNixPerObjectSectionsToRegister`, `ELFNixJITDylibDepInfo`, `ELFNixJITDylibDepInfoMap`, `dlopen_mode`, `SPSELFNixPerObjectSectionsToRegister`, `SPSELFNixJITDylibDepInfo`, and `SPSELFNixJITDylibDepInfoMap`.

## Control Flow

JITLink-side code serializes EH-frame and thread-data ranges as `ELFNixPerObjectSectionsToRegister`. The runtime deserializes the tuple, registers the ranges, and later uses the dlfcn/atexit APIs from JITed code. Dependency maps are serialized as sequences keyed by JITDylib header address.

## Dependencies

The header depends on `common.h`, `executor_address.h`, `simple_packed_serialization.h` through executor address serialization, and STL vector/unordered-map types included transitively by the used headers.

## Integration Points

This header is shared between `elfnix_platform.cpp` and callers that need to build compatible wrapper-function payloads. It is the contract for ELF ORC platform metadata and exported runtime function names.

## Risks

The serialized field order for per-object sections must stay in sync with the JIT-side protocol. Mode flag values must remain stable for JITed code. Header declarations assume the implementation provides process-wide singleton behavior.

## Test and Build Signals

Build signals are successful serialization trait instantiation and exported ELF platform symbols. Runtime signals include object-section registration receiving correct EH frame and TLS ranges, and dlfcn/atexit calls resolving to the ELF platform runtime implementation.
