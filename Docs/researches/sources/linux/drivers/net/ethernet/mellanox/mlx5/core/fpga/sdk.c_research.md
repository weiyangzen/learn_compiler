# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/fpga/sdk.c

## Purpose

This file exposes the in-kernel mlx5 Innova FPGA SDK wrappers. It provides exported APIs for sandbox QP connections, FPGA memory reads/writes over the access register path, and SBU capability retrieval.

## Important APIs/Data Structures

- `mlx5_fpga_sbu_conn_create()`, `mlx5_fpga_sbu_conn_destroy()`, and `mlx5_fpga_sbu_conn_sendmsg()` wrap the internal connection implementation for sandbox QPs and are exported.
- `mlx5_fpga_mem_read()` and `mlx5_fpga_mem_write()` expose FPGA address-space access and return the byte count on success.
- `mlx5_fpga_get_sbu_caps()` reads sandbox capability data into a caller buffer.
- Internal helpers `mlx5_fpga_mem_read_i2c()` and `mlx5_fpga_mem_write_i2c()` implement chunked I2C-style register access using `mlx5_fpga_access_reg()`.

## Control Flow

The connection wrappers simply delegate to `mlx5_fpga_conn_create()`, `mlx5_fpga_conn_destroy()`, and `mlx5_fpga_conn_send()` with `MLX5_FPGA_QPC_QP_TYPE_SANDBOX_QP`.

Memory access validates a nonzero size and an attached `mdev`, then loops until the requested byte count is done. Each iteration chooses at most `MLX5_FPGA_ACCESS_REG_SIZE_MAX` bytes and calls `mlx5_fpga_access_reg()` with read or write mode. Public read/write functions dispatch on `enum mlx5_fpga_access_type`; the only supported value is the I2C path, and unsupported values return `-EACCES`.

SBU capability retrieval delegates to `mlx5_fpga_sbu_caps()` using the underlying core device.

## Dependencies

The file depends on `fpga/core.h` for device state and logging, `fpga/conn.h` for connection primitives, `fpga/sdk.h` for exported API declarations and DMA buffer types, and `fpga/cmd.c` helpers for register/SBU access. It uses Linux kernel export symbols for client drivers.

## Integration Points

In-kernel FPGA client drivers consume the exported SDK functions. The connection APIs integrate with `conn.c` receive and send completion callback contracts. Memory access integrates with low-level command/register helpers in `cmd.c`. The APIs require a valid `struct mlx5_fpga_device` produced by `core.c` and a successfully started FPGA device for meaningful operation.

## Risks

The public read/write documentation says success returns zero, but the implementation returns `size` on success; callers must follow implementation behavior or risk treating successful transfers as errors. `MLX5_FPGA_ACCESS_TYPE_DONTCARE` aliases I2C to zero, so there is no faster alternate path despite the enum name. Multi-chunk reads/writes are not atomic, so device-side changes can interleave. The helpers check `fdev->mdev` but do not validate broader FPGA start state.

## Test/Build Signals

Build signals include exported symbol resolution for SDK consumers. Runtime signals include successful SBU connection creation, send completion callbacks, memory read/write returning requested byte counts, and SBU capability retrieval. Failure cases include zero-length reads/writes returning `-EINVAL`, disconnected devices returning `-ENOTCONN`, and unsupported access types returning `-EACCES`.
