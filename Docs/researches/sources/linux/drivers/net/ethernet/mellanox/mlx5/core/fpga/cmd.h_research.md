# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/fpga/cmd.h

## Purpose

This header defines the internal mlx5 FPGA command contract used by FPGA core, connection, and SDK code. It names FPGA IDs, image/status enums, query and counter result structures, QP field-select bits, and the command helper prototypes implemented by `fpga/cmd.c`.

## Important APIs/Data Structures

- `enum mlx5_fpga_id` identifies supported Innova FPGA card families: Newton, Edison, Morse, and MorseQ.
- `enum mlx5_fpga_image` distinguishes user and factory images.
- `enum mlx5_fpga_status` represents firmware load status: success, failure, in progress, or none.
- `struct mlx5_fpga_query` carries admin image, operational image, and load status returned by the control register query.
- `enum mlx5_fpga_qpc_field_select` currently exposes `MLX5_FPGA_QPC_STATE` for QP modify commands.
- `struct mlx5_fpga_qp_counters` stores FPGA QP packet and drop counters.
- Function prototypes cover capability access, control operations, register access, SBU caps, and FPGA QP lifecycle.

## Control Flow

The header itself has no runtime control flow. It controls compile-time coupling by exposing only command-level primitives rather than connection internals. Callers construct command contexts or result containers, call the declared helper, and interpret normal Linux errno returns. QP state changes are expressed through a field-select mask so modify operations can target only selected FPGA QPC fields.

## Dependencies

It includes `<linux/mlx5/driver.h>` for `struct mlx5_core_dev` and common mlx5 definitions. Structure layouts referenced by the prototypes, such as FPGA QPC buffers, are not declared here; callers use generated IFC macros and opaque `void *` payloads.

## Integration Points

`fpga/core.h` includes this header so FPGA device lifecycle code can query and control the card. `fpga/core.c` uses the image/status enums for load checks and logging. `fpga/conn.c` uses QP helpers and `MLX5_FPGA_QPC_STATE` while creating a host QP paired with an FPGA QP. `fpga/sdk.c` uses `mlx5_fpga_access_reg()` and `mlx5_fpga_sbu_caps()` to expose memory/capability APIs.

## Risks

The include guard name `__MLX5_FPGA_H__` is broad relative to the file name, so future headers must avoid collisions. QP helper payloads are opaque `void *`, which keeps the header small but pushes layout correctness to callers. The enum values are firmware ABI-facing; changing them would break command interpretation. The status enum uses `0xFFFF` for none, so storage type and comparisons must preserve that value.

## Test/Build Signals

Build signals are direct: all FPGA command users should compile when this header is included, and duplicate declarations should not appear elsewhere. Runtime validation comes from the `.c` users: capability query, device load check, FPGA QP setup, and QP counter query all exercise declarations from this header.
