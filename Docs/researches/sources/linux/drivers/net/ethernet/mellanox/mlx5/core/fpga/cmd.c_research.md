# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/fpga/cmd.c

## Purpose

This file provides low-level firmware command and register helpers for mlx5 FPGA support. It reads FPGA capabilities and control state, performs aligned memory/register access through the FPGA access register, controls sandbox operations, and creates/modifies/queries/destroys FPGA-side QPs.

## Important APIs/Data Structures

- `mlx5_fpga_access_reg()` is the generic aligned read/write path for `MLX5_REG_FPGA_ACCESS_REG`.
- `mlx5_fpga_caps()` fills `dev->caps.fpga` from `MLX5_REG_FPGA_CAP`.
- `mlx5_fpga_ctrl_op()` issues FPGA control operations through `MLX5_REG_FPGA_CTRL`.
- `mlx5_fpga_sbu_caps()` reads sandbox extended capabilities from an FPGA address in chunks.
- `mlx5_fpga_query()` returns `struct mlx5_fpga_query` status and image selection information.
- QP APIs include `mlx5_fpga_create_qp()`, `mlx5_fpga_modify_qp()`, `mlx5_fpga_query_qp()`, `mlx5_fpga_query_qp_counters()`, and `mlx5_fpga_destroy_qp()`.

## Control Flow

Register access validates that both size and address are 4-byte aligned and that the size does not exceed `MLX5_FPGA_ACCESS_REG_SIZE_MAX`. For writes, it copies payload bytes into the command input; for reads, it copies returned payload bytes back to the caller.

Capability and control helpers are thin wrappers around `mlx5_core_access_reg()`. `mlx5_fpga_sbu_caps()` reads the capability byte range advertised in FPGA capabilities, bounds it by the caller buffer size, then loops over access-register-sized chunks.

The QP helpers build command input buffers with the relevant opcode and fields, execute mlx5 command opcodes, and copy firmware-returned QP context or counters into caller-owned objects. Create returns both updated FPGA QPC data and the allocated FPGA QPN.

## Dependencies

The implementation depends on mlx5 command execution helpers, access-register helpers, generated IFC field macros, and `struct mlx5_core_dev`. It consumes declarations from `fpga/cmd.h` and logs errors through core logging helpers. The chunked SBU capability path depends on FPGA capability fields `sandbox_extended_caps_len` and `sandbox_extended_caps_addr`.

## Integration Points

`fpga/core.c` uses capability, query, and control helpers during FPGA device start/stop. `fpga/conn.c` uses the FPGA QP command helpers to create and activate the remote FPGA QP used for sandbox communication. `fpga/sdk.c` exposes memory and SBU capability access to in-kernel client drivers by calling these helpers.

## Risks

Alignment and maximum-size checks are strict; callers that pass unaligned access sizes or addresses get `-EINVAL`. `mlx5_fpga_sbu_caps()` relies on `void *` pointer arithmetic, which is accepted in the kernel build style but requires care if refactored. QP context copies are fixed to generated field sizes; mismatches with firmware structure layout would corrupt command payloads. Most destroy/dealloc command paths return firmware errors but do not do additional local state validation.

## Test/Build Signals

Build signals are availability of generated FPGA command/register definitions and callers under `CONFIG_MLX5_FPGA`. Runtime signals include successful FPGA capability reads, status query logs from `fpga/core.c`, sandbox capability reads through SDK, and FPGA QP create/query/destroy command success. Failure signals include `-EINVAL` for unaligned access, warnings from SBU capability reads, and firmware command errors from QP lifecycle calls.
