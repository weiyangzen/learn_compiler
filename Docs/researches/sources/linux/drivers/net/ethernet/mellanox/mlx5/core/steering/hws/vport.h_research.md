# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/vport.h

## Purpose
`vport.h` declares the HWS vport GVMI cache API. It is a small interface used by context setup and action/rule code that needs a vport's GVMI.

## Important APIs and Data Structures
- `mlx5hws_vport_init_vports()` initializes per-context vport cache state.
- `mlx5hws_vport_uninit_vports()` destroys that cache state.
- `mlx5hws_vport_get_gvmi()` resolves a vport number to a GVMI.
- Data structures are not declared here directly; they are members of `struct mlx5hws_context`.

## Control Flow
The header defines a simple lifecycle: initialize during context setup, resolve GVMI values while programming steering objects, and uninitialize during context teardown.

## Dependencies
- Depends on visible declarations for `struct mlx5hws_context` from included HWS headers.
- Implemented by `vport.c`.

## Integration Points
- Included by HWS modules that need to map vport IDs to GVMI values.
- The API pairs with command-layer GVMI queries and context capability state.

## Risks
- The header does not document that lookup is valid only for eswitch-manager contexts; callers need to know that from implementation or higher-level contracts.
- No explicit locking contract is stated in the prototypes, though the implementation uses xarray insertion/load.

## Test and Build Signals
- Build should catch prototype drift with `vport.c`.
- API tests should confirm callers handle `-EINVAL` for contexts without eswitch-manager capability.
