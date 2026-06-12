# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/rss.h

## Purpose
Declares the mlx5e RSS context interface for RX resource management and flow steering consumers.

## Important APIs and Data Structures
Defines `enum mlx5e_rss_init_type`, `struct mlx5e_rss_init_params`, `struct mlx5e_rss_params`, and the opaque `struct mlx5e_rss`. It declares indirection helpers, context creation/cleanup, refcount helpers, TIR/RQT accessors, lazy TIR obtain, enable/disable, packet merge updates, RXFH accessors, hash parameter accessors, and uniform table setup.

## Control Flow
This header defines lifecycle sequencing for callers: initialize with either no TIRs or full TIRs, optionally obtain missing TIRs lazily, enable against RQNs, adjust configuration, disable, then cleanup when refcount permits.

## Dependencies
Includes `rqt.h`, `tir.h`, and `fs.h`. It depends on mlx5 traffic-type enums, packet merge structures, RSS hash parameter structures, and mlx5 core device definitions supplied by included headers.

## Integration Points
Used by `rx_res.h` and `rx_res.c` to expose default and additional RSS contexts. `reporter_rx.c` uses valid-TIR and TIRN accessors for health diagnostics. Flow steering code can obtain RSS TIRNs through RX resource wrappers.

## Risks
The context is opaque, so misuse is mostly lifecycle misuse: callers must observe refcounts, respect inner-flow-table support, and pass valid RQN/vHCA arrays when enabling or changing indirection.

## Test/Build Signals
Compile signals are prototype consistency with `rss.c` and consumers. Runtime coverage comes from RSS creation, additional RSS contexts, packet merge reconfiguration, and ethtool RSS hash/indirection operations.
