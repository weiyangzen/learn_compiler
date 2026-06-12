# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/fpga/conn.c

## Purpose

This file implements the transport connection between the host mlx5 device and its FPGA sandbox. It allocates RoCE-related resources, creates host CQs/QPs, creates a matching FPGA QP, transitions both sides into an active RC connection, posts receive buffers, sends DMA buffers, processes completions, and tears all resources down.

## Important APIs/Data Structures

- `mlx5_fpga_conn_create()` creates a connection from `struct mlx5_fpga_conn_attr` and an FPGA QP type.
- `mlx5_fpga_conn_destroy()` deactivates and destroys the connection and all associated hardware/software resources.
- `mlx5_fpga_conn_send()` maps a caller buffer for DMA, posts it to the SQ, or queues it on the SQ backlog when full.
- `mlx5_fpga_conn_device_init()` and `mlx5_fpga_conn_device_cleanup()` allocate per-FPGA connection resources: RoCE enablement, UAR, PD, and PA-mode mkey.
- `struct mlx5_fpga_conn` owns callbacks, FPGA QPC/QPN, CQ work queue/tasklet/core CQ, host QP work queue, SQ/RQ producer-consumer indexes, buffer arrays, SGID index, and SQ backlog.

## Control Flow

Device-level initialization enables RoCE, obtains a UAR page, allocates a PD, and creates a memory key that allows local read/write access. Connection creation validates the receive callback, allocates a connection, derives a link-local IPv6 address from the device MAC, reserves and programs an SGID, creates a CQ, arms it, creates a host RC QP, fills the FPGA QPC, creates the FPGA QP, and calls `mlx5_fpga_conn_connect()`.

Connection activation first marks the FPGA QP active through `mlx5_fpga_modify_qp()`, resets the host QP, moves it through INIT, posts receive buffers until the RQ is full, then moves the QP through RTR and RTS. Send path maps up to two SG entries, takes the SQ lock, posts immediately when there is room, or appends the buffer to the backlog.

CQ handling runs either from the CQ completion callback or a tasklet. It polls CQEs up to `MLX5_FPGA_CQ_BUDGET`, dispatches request completions to SQ handling and response completions to RQ handling, updates the CQ doorbell, and re-arms or reschedules as needed. SQ completions unmap DMA, invoke the caller completion callback, and drain one backlog buffer while preserving order. RQ completions unmap the receive buffer, call the receive callback, reset the buffer length, and repost it.

## Dependencies

The file depends on mlx5 work queue, CQ, QP, command, DMA, RoCE GID, UAR, PD, and mkey APIs. It uses `fpga/cmd.h` indirectly through `fpga/conn.h` and `fpga/core.h`, `linux/mlx5/vport.h` for vport/RoCE helpers, `net/addrconf.h` for EUI-64 IPv6 construction, and generated IFC command field macros.

## Integration Points

`fpga/core.c` calls device init/cleanup during FPGA start/stop. `fpga/sdk.c` wraps create/destroy/send as the exported SBU connection API for in-kernel FPGA clients. Completion callbacks and receive callbacks are supplied by the consumer through `struct mlx5_fpga_conn_attr`. The remote FPGA QP lifecycle is handled through `fpga/cmd.c`.

## Risks

This is the highest-risk FPGA file because DMA mapping, CQ/tasklet execution, QP active state, and teardown overlap. `mlx5_fpga_conn_destroy()` disables tasklets and synchronizes the CQ IRQ before destroying QPs, but senders must stop using the connection before destroy. SQ backlog buffers are mapped before queueing; cleanup must unmap both posted and backlog buffers. The receive callback is invoked before the buffer is reposted and must not retain it beyond the callback contract. The loop that posts receive buffers stops only when posting fails, so RQ sizing and allocation behavior directly affect startup latency and memory use.

## Test/Build Signals

Build signals include successful compilation with mlx5 CQ/QP work queue helpers and FPGA command definitions. Runtime signals include successful RoCE enablement, UAR/PD/mkey allocation logs, created CQ/QP logs, FPGA QPN logs, receive callback delivery, send completion callbacks, and clean teardown without DMA mapping warnings. Error paths can be exercised by failing SGID allocation, CQ creation, QP creation, or FPGA QP activation.
