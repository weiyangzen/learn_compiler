# Research: sources/linux/tools/testing/shared/xarray-shared.h

## Purpose
Provides common configuration for userspace xarray tests.

## Important APIs/Data Structures
Includes `shared.h` and defines include guard `__XARRAY_SHARED_H__` plus `XA_DEBUG`.

## Control Flow
Xarray shim and tests include this header to enable debug xarray code and base compatibility definitions before kernel source inclusion.

## Dependencies
Depends on `shared.h` and the shared Linux compatibility layer.

## Integration Points
Pairs with `xarray-shared.c` for compiling `lib/xarray.c` in userspace.

## Risks
Debug configuration can change behavior relative to production kernel builds; missing base shims surface as compile errors.

## Test/Build Signals
Xarray shim build and debug test behavior validate the header.
