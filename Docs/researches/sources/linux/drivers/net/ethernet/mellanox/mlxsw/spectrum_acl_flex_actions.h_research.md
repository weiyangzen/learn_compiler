# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_flex_actions.h

## Purpose
This header declares the Spectrum ACL flexible-action lifecycle boundary. It lets the broader Spectrum driver initialize and tear down the core AFA object without exposing the hardware adapter implementation details in `spectrum_acl_flex_actions.c`.

## Important APIs/Data Structures
The header exports `mlxsw_sp_afa_init(struct mlxsw_sp *mlxsw_sp)` and `mlxsw_sp_afa_fini(struct mlxsw_sp *mlxsw_sp)`. It includes `spectrum.h` for `struct mlxsw_sp`.

## Control Flow
The header has no executable flow. Callers invoke init during Spectrum ACL/device setup after the device-specific `mlxsw_sp->afa_ops` table has been selected, and invoke fini during teardown to destroy the AFA object.

## Dependencies
The only direct dependency is `spectrum.h`. The implementation behind these prototypes depends on the core AFA encoder and Spectrum hardware resource managers.

## Integration Points
This is included by code that owns ACL action infrastructure setup. The initialized `mlxsw_sp->afa` is consumed by ACL rule-info creation in `spectrum_acl.c`, and action blocks created there are later written by TCAM entry code.

## Risks
Because the header only declares lifecycle functions, the main risk is ordering: init must occur before ACL rules create AFA blocks, and fini must occur only after all rules and action blocks are gone. The selected `mlxsw_sp->afa_ops` must match the hardware generation before init is called.

## Test/Build Signals
Build signal is successful inclusion and prototype matching with `spectrum_acl_flex_actions.c`. Runtime signal is successful `mlxsw_sp_afa_init` during driver setup and no leaked action resources when `mlxsw_sp_afa_fini` runs.
