# Research: sources/linux/tools/testing/shared/linux/xarray.h

## Purpose
Adapts the kernel xarray API for userspace shared tests.

## Important APIs/Data Structures
Includes generated `map-shift.h` and forwards to `../../../../include/linux/xarray.h`.

## Control Flow
Consumers get kernel xarray declarations configured by generated shift constants and backed by userspace shims.

## Dependencies
Depends on generated headers, radix/tree/RCU compatibility, and kernel xarray header dependencies.

## Integration Points
Pairs with `xarray-shared.c` and `xarray-shared.h` for userspace xarray testing.

## Risks
Generated constants must match the target build; missing transitive shims can break compilation.

## Test/Build Signals
Xarray shared test build/run success validates the adapter.
