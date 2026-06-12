# Research: sources/gcc/libgomp/config/accel/target-cxa-dso-dtor.c

## Purpose
This file fixes device-side C++ DSO destruction compatibility by defining `__dso_handle` explicitly and providing a real offload-side `__GCC_offload___cxa_finalize`.

## Important APIs/Data Structures
The two key symbols are `attribute_hidden void * const __dso_handle = 0` and `__GCC_offload___cxa_finalize(void *dso_handle)`, which forwards to `__cxa_finalize`.

## Control Flow
There is no complex flow: if the file is linked because `__dso_handle` was referenced, the weak dummy finalizer from libgcc is overridden and runtime finalization calls are routed to `__cxa_finalize`.

## Dependencies
It depends on `libgomp.h` and the Itanium C++ ABI expectation around `__cxa_atexit`, `__cxa_finalize`, and `__dso_handle`.

## Integration Points
This file sits at the host/device ABI boundary for offloaded C++ code, especially on NVPTX and GCN where device linking behavior around `__dso_handle` differs from host environments.

## Risks
ABI mismatches here show up as link failures or missed destructor execution. The comments make clear this file exists to paper over target-specific linker/runtime oddities.

## Test/Build Signals
Signals include successful device linking of code that uses `__cxa_atexit` and correct finalizer invocation on offloaded C++ runtimes.
