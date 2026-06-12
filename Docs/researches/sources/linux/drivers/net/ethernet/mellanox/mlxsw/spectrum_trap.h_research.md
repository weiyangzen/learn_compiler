# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_trap.h

## Purpose
This header defines Spectrum trap state shared between trap implementation and Spectrum core setup. It exposes the trap container and ASIC-specific trap operation tables.

## Important APIs/Data Structures
`struct mlxsw_sp_trap` owns dynamically constructed arrays of policer, group, and trap items, their counts, the thin policer hardware ID, maximum hardware policer count, and a flexible bitmap tracking policer usage. `struct mlxsw_sp_trap_ops` supplies ASIC-specific `groups_init()` and `traps_init()` callbacks that return extra group and trap item arrays to concatenate with common definitions.

## Control Flow
There is no executable flow in the header. Initialization code allocates a `struct mlxsw_sp_trap` with enough bitmap storage, selects `mlxsw_sp1_trap_ops` or `mlxsw_sp2_trap_ops`, then lets `spectrum_trap.c` populate and register policers, groups, and traps.

## Dependencies
The header includes Linux list definitions and devlink declarations, and forward-depends on private item types declared in `spectrum_trap.c`. It assumes the surrounding Spectrum device structure stores a pointer to this trap object and an ASIC-selected ops table.

## Integration Points
Spectrum core initialization uses the exported `mlxsw_sp1_trap_ops` and `mlxsw_sp2_trap_ops` to select trap behavior. Trap implementation uses the flexible bitmap to allocate hardware policers and stores devlink registration arrays in the struct.

## Risks
The flexible `policers_usage[]` member means allocation size must include bitmap storage for `max_policers`; underallocation would corrupt adjacent memory. The item arrays are private by declaration only, so code outside `spectrum_trap.c` should not dereference them without full definitions.

## Test/Build Signals
Compile-time coverage confirms struct users agree on flexible-array layout and ops prototypes. Runtime signals include successful allocation for the advertised `max_policers`, correct ASIC-specific trap array selection, and no leaks after `mlxsw_sp_devlink_traps_fini()`.
