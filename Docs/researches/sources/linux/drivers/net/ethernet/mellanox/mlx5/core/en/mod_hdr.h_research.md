# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/mod_hdr.h

## Purpose
Defines the mlx5e TC modify-header action builder and cache interface.

## Important APIs/Data Structures
`struct mlx5e_tc_mod_hdr_acts` tracks action count, capacity, static/dynamic ownership, and action storage. `DECLARE_MOD_HDR_ACTS_ACTIONS` and `DECLARE_MOD_HDR_ACTS` help create stack/static action arrays. The opaque `struct mlx5e_mod_hdr_handle` represents a cached firmware modify-header object.

## Control Flow
Action parsers request space with `mlx5e_mod_hdr_alloc()`, fill the returned action slot, and later attach the completed array with `mlx5e_mod_hdr_attach()`. Flow teardown calls `mlx5e_mod_hdr_detach()` and action parsing cleanup calls `mlx5e_mod_hdr_dealloc()`.

## Dependencies
Includes Linux hashtable support and `linux/mlx5/fs.h`. The inline `mlx5e_mod_hdr_max_actions()` queries either FDB or NIC RX flow-table capabilities depending on namespace.

## Integration Points
Used by mlx5e TC action code to translate software pedit/set actions into firmware modify-header objects. The table object is shared by callers through `struct mod_hdr_tbl` declared elsewhere.

## Risks
Callers must increment `num_actions` consistently after receiving a slot. Static action arrays are not freed; dynamic arrays are. Namespace mismatch can select the wrong max-action capability.

## Test/Build Signals
Build coverage requires both FDB and NIC RX namespace constants. Runtime signals include successful pedit/set offloads, `-ENOSPC` when action arrays exceed capability, and no warnings on table destroy.
