# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/aso.h

## Purpose
Defines the public ASO WQE layout, constants, condition/data-mask enums, opcode modifiers, and helper prototypes for mlx5 accelerated state object access.

## Important APIs/Data Structures
Key structures are `struct mlx5_wqe_aso_ctrl_seg`, `struct mlx5_wqe_aso_data_seg`, `struct mlx5_aso_wqe`, and `struct mlx5_aso_wqe_data`. Constants compute WQE basic-block counts and DS counts. Enums define logical operands, comparison conditions, data mask modes, and ASO opcode modifiers for IPsec, flow meter, and MACsec.

## Control Flow
The header contains no runtime flow. It defines the binary WQE contract consumed by `aso.c` and higher-level accelerator modules. Callers build or fill the ASO control/data segments, then use the declared helpers to post and poll.

## Dependencies
Includes `linux/mlx5/qp.h` and `mlx5_core.h`, and depends on mlx5 send WQE segment definitions and endian-annotated kernel integer types.

## Integration Points
Included by mlx5 accelerator implementations that need generic ASO access. The opcode modifier enum maps feature-specific operations to the generic `MLX5_OPCODE_ACCESS_ASO` WQE built in `aso.c`.

## Risks
The layout is hardware-facing and must remain packed according to mlx5 WQE expectations. `ASO_CTRL_READ_EN` is defined twice, which is harmless but worth noticing for cleanup. Incorrect DS count or WQEBB sizing would corrupt SQ posting.

## Test/Build Signals
Compile users with `sizeof()`-based WQEBB macros and verify generated WQEs against firmware expectations. Runtime coverage comes from ASO users that post IPsec, flow meter, or MACsec operations and receive valid CQEs.
