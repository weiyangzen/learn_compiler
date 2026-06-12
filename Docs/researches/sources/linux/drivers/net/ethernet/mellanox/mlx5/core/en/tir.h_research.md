# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tir.h

## Purpose
Declares the mlx5e TIR builder API and the small public data structures used to configure RSS hashing and track created TIR objects.

## Important APIs/Data Structures
`struct mlx5e_rss_params_hash` contains hash function, Toeplitz key, and symmetric hashing flag. `struct mlx5e_rss_params_traffic_type` contains L3/L4 protocol selectors and selected RX hash fields. `struct mlx5e_tir` stores the mlx5 device, TIR number, and optional list linkage.

Builder declarations cover allocation, freeing, clearing, inline/direct RQ setup, RQT setup, packet merge, RSS, direct mode, self-loopback blocking, and TLS. Lifecycle declarations cover init, destroy, TIR number access, and modify.

## Control Flow
Callers construct command context through a builder, pass it to `mlx5e_tir_init` for creation, read the TIR number via `mlx5e_tir_get_tirn`, optionally modify with a modify-mode builder, and eventually call destroy.

## Dependencies
Uses Linux kernel types and forward declarations for mlx5 core device, TIR builder, and packet merge parameter. Implementation depends on mlx5 command layouts and transport-domain resources.

## Integration Points
Consumed by RX resource setup, RSS, trap queue setup, TLS offload, and any code needing a hardware TIR number as a flow destination.

## Risks
The header hides builder internals, so callers must use the builder API rather than writing command buffers. TIR list ownership is controlled by the `reg` argument to init, and destroy must be called exactly once per successful init.

## Test/Build Signals
Build tests should catch prototype drift against `tir.c`. Runtime signals are successful RX steering, correct RSS distribution, and successful trap/TLS TIR creation and teardown.
