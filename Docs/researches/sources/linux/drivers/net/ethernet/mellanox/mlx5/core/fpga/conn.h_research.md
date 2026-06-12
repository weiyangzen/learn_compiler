# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/fpga/conn.h

## Purpose

This header declares the internal FPGA connection object and connection lifecycle APIs used by mlx5 FPGA core and SDK code. It captures the private host-to-FPGA RC QP state that `conn.c` manages.

## Important APIs/Data Structures

- `struct mlx5_fpga_conn` is the central private connection state. It stores the parent FPGA device, receive callback and argument, FPGA QPC buffer/QPN, CQ state, and host QP state.
- The embedded CQ state contains `struct mlx5_cqwq`, `struct mlx5_wq_ctrl`, `struct mlx5_core_cq`, and a tasklet.
- The embedded QP state contains active flag, SGID index, host work queue/control objects, QPN, SQ state, and RQ state.
- SQ state has a spinlock, producer/consumer counters, size, posted buffer array, and backlog list.
- RQ state has producer/consumer counters, size, and posted buffer array.
- Public internal APIs are `mlx5_fpga_conn_device_init()`, `mlx5_fpga_conn_device_cleanup()`, `mlx5_fpga_conn_create()`, `mlx5_fpga_conn_destroy()`, and `mlx5_fpga_conn_send()`.

## Control Flow

The header does not implement logic, but it documents object ownership by layout. Device-level resources must be initialized before any connection is created. A connection is created with `struct mlx5_fpga_conn_attr`, used through `mlx5_fpga_conn_send()`, and destroyed with `mlx5_fpga_conn_destroy()`. The QP type argument allows callers to choose the FPGA-side QP kind while reusing the same host connection machinery.

## Dependencies

It includes mlx5 CQ and QP public headers, `fpga/core.h` for `struct mlx5_fpga_device`, `fpga/sdk.h` for DMA buffer and connection attribute types, and `wq.h` for mlx5 work queue structures. It is only meaningful when FPGA support is enabled through the surrounding build configuration.

## Integration Points

`fpga/conn.c` implements every declaration and owns all fields. `fpga/sdk.c` exposes a narrower SBU-specific wrapper over these functions. `fpga/core.c` calls the device-level init/cleanup functions as part of FPGA device start/stop.

## Risks

The header exposes the full private layout rather than an opaque connection type to internal users, so accidental external field mutation is possible within the FPGA subsystem. SQ state is explicitly protected by `sq.lock`, but RQ and CQ state rely on the control flow in `conn.c`; new users must not assume those fields are independently synchronized. Callback pointers in the object must remain valid until destroy completes.

## Test/Build Signals

Build signals are that `conn.c`, `sdk.c`, and `core.c` compile against this header with no duplicate structure definitions. Runtime signals are indirect: successful device connection initialization, send/receive operation, and teardown prove that the declared state layout matches implementation expectations.
