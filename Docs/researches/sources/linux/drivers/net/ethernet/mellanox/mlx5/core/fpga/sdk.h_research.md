# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/fpga/sdk.h

## Purpose

This header defines the in-kernel Innova FPGA SDK API exposed by mlx5. It documents the supported FPGA memory access type, DMA buffer format, connection attributes, sandbox connection lifecycle functions, send API, memory read/write API, and SBU capability query API.

## Important APIs/Data Structures

- `enum mlx5_fpga_access_type` defines `MLX5_FPGA_ACCESS_TYPE_I2C` and `MLX5_FPGA_ACCESS_TYPE_DONTCARE`, currently both value zero.
- `struct mlx5_fpga_dma_entry` describes a virtual buffer segment, size, and DMA address.
- `struct mlx5_fpga_dma_buf` carries DMA direction, up to two SG entries, backlog list linkage, and an optional TX completion callback.
- `struct mlx5_fpga_conn_attr` provides TX/RX queue sizes, receive callback, and callback context.
- Public API declarations include sandbox connection create/destroy/send, FPGA memory read/write, and `mlx5_fpga_get_sbu_caps()`.
- Constants include `SBU_QP_QUEUE_SIZE` and `MLX5_FPGA_CMD_TIMEOUT_MSEC`.

## Control Flow

This header establishes the consumer-facing callback and ownership flow. A client creates a sandbox connection with attributes, receives packets through `recv_cb`, sends packets through `mlx5_fpga_sbu_conn_sendmsg()`, waits for optional TX completion callbacks before modifying or freeing sent buffers, and eventually destroys the connection. Memory read/write calls are synchronous and may sleep.

## Dependencies

It includes `<linux/types.h>` and `<linux/dma-direction.h>` and forward-declares `struct mlx5_fpga_conn` and `struct mlx5_fpga_device`. It relies on `struct list_head` being available to users through included kernel context, because `struct mlx5_fpga_dma_buf` embeds one.

## Integration Points

`fpga/sdk.c` implements and exports the declared functions. `fpga/conn.c` consumes `struct mlx5_fpga_conn_attr` and `struct mlx5_fpga_dma_buf` directly. In-kernel FPGA client drivers include this header to interact with the sandbox and FPGA memory address space without depending on lower-level mlx5 command details.

## Risks

The documented return value for `mlx5_fpga_mem_read()` and `mlx5_fpga_mem_write()` says zero on success, while the implementation returns the requested size. Receive callback documentation says the buffer may be reused after callback return, so clients must copy data if they need to retain it. The send buffer lifetime rule is strict: the buffer cannot be modified or freed before completion. The two-entry SG limit is fixed by the ABI of this internal SDK.

## Test/Build Signals

Build signals include SDK consumers compiling with only forward-declared connection/device handles and the exposed buffer structures. Runtime signals are produced by `sdk.c` and `conn.c`: connection callbacks firing, send completions delivered with status, memory access calls returning expected lengths or errno, and capability reads succeeding with a sufficiently large buffer.
