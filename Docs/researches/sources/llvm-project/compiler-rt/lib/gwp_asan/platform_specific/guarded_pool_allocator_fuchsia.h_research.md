# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/platform_specific/guarded_pool_allocator_fuchsia.h

## Purpose
This header declares Fuchsia-specific guarded-pool platform data.

## Important APIs/Data Structures
When `__Fuchsia__` is defined, it defines `gwp_asan::PlatformSpecificMapData` with a `zx_handle_t Vmar` field.

## Control Flow
There is no runtime flow. Preprocessor guards expose the type only on Fuchsia.

## Dependencies
It depends on `<zircon/types.h>`.

## Integration Points
`GuardedPoolAllocator` includes this header and uses `GuardedPagePoolPlatformData` for Fuchsia VMAR management in the platform `.cpp`.

## Risks
The type must remain available exactly when the Fuchsia allocator implementation is compiled. Missing initialization or invalid handles can break mapping cleanup.

## Test/Build Signals
Fuchsia compiler-rt builds validate the preprocessor selection and type availability.
