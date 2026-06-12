# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/diag/reporter_vnic.h

## Purpose
Declares the mlx5 vNIC devlink health reporter API.

## Important APIs/Data Structures
- `mlx5_reporter_vnic_create()` and `mlx5_reporter_vnic_destroy()` manage reporter lifetime.
- `mlx5_reporter_vnic_diagnose_counters()` emits vNIC counter diagnostics to a `devlink_fmsg`.

## Control Flow
This header has no runtime flow. Callers create the reporter during device diagnostics setup, invoke diagnose helpers from reporter callbacks, and destroy the reporter during teardown.

## Dependencies
Depends on `mlx5_core.h` and devlink fmsg types available through included context.

## Integration Points
Included by `reporter_vnic.c` and any core health setup code that owns vNIC reporter lifetime.

## Risks
Prototype drift between reporter implementation and health setup would break builds. Passing an uninitialized `devlink_fmsg` or unsupported device counters would fail at runtime in the implementation.

## Test/Build Signals
Compile verifies prototypes. Runtime signals are successful devlink reporter creation, diagnosis, and teardown.
