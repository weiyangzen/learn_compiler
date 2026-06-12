# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_common.c

## Purpose
`en_common.c` manages mlx5e global NIC resources shared by netdevices on the same device: protection domain, transport domain, memory key, BFREG doorbells, per-port/per-TC TIS objects, crypto DEK private state, and TIR loopback modification.

## Important APIs/Data Structures
- `mlx5e_mkey_set_relaxed_ordering()` programs relaxed ordering flags into an mkey context.
- `mlx5e_create_mkey()` creates a physical-address access mkey for mlx5e DMA use.
- `mlx5e_create_tis()` and `mlx5e_destroy_tis()` wrap core TIS creation/destruction with transport-domain and LACP affinity fields.
- `mlx5e_create_mdev_resources()` allocates PD, TD, mkey, BFREGs, optional TIS matrix, TIR list lock, and crypto DEK private state.
- `mlx5e_destroy_mdev_resources()` unwinds all resources and clears the hardware-object storage.
- `mlx5e_modify_tirs_lb()` updates self-loopback settings for every TIR on the transport-domain list.

## Control Flow
Resource creation allocates PD then TD, creates the shared mkey, allocates a bounded number of BFREG doorbells from the devlink driverinit parameter and channel limit, optionally creates TIS objects for every LAG port and TC, initializes the TIR list, and initializes crypto DEK support. Error paths unwind in reverse order. Destruction cleans DEK state, TIS objects, BFREGs, mkey, TD, and PD. Loopback modification builds a temporary TIR builder, walks the protected TIR list, modifies each TIR, and stops on first error.

## Dependencies
This file depends on mlx5 core resource commands, LAG helpers, devlink parameter access, crypto DEK init/cleanup, TIR builder APIs, and shared structures in `en.h` and `devlink.h`.

## Integration Points
mlx5e profile/probe code calls `mlx5e_create_mdev_resources()` before netdev channels and acceleration features need common hardware objects. kTLS and MACsec use the shared PD/TD/mkey and crypto infrastructure. TIS numbers created here are used by TX queue setup. TIR loopback modification integrates with netdev loopback and steering behavior.

## Risks
Partial BFREG allocation is allowed and only warns, so callers must honor `res->num_bfregs`. TIS unwind logic uses nested loop indices and must destroy only successfully created objects. `mlx5e_create_tis()` adds strict LAG TX port affinity for LACP owners, which affects traffic distribution. DEK init failure is logged but non-fatal, leaving `dek_priv` NULL.

## Test/Build Signals
Build signals include availability of devlink generic doorbell parameter, mlx5 LAG helpers, and crypto APIs. Runtime signals include successful PD/TD/mkey allocation at device bring-up, usable BFREG count, TIS creation for all active LAG ports and TCs, clean teardown without resource leaks, and successful TIR loopback toggles.
