# Research: sources/linux/drivers/rpmsg/qcom_smd.c

## Purpose
This file implements Qualcomm Shared Memory Driver transport for rpmsg. It discovers SMD channels in SMEM allocation tables, models each edge and channel, handles state handshakes, moves packet data through shared ring buffers, and registers rpmsg devices plus rpmsg control character devices.

## Important APIs and data structures
Important structures include `struct qcom_smd_edge`, `struct qcom_smd_channel`, `struct qcom_smd_device`, and `struct qcom_smd_endpoint`. Shared-memory metadata is represented by byte and word aligned channel-info pairs plus `struct qcom_smd_alloc_entry`. The exported APIs are `qcom_smd_register_edge()` and `qcom_smd_unregister_edge()`. Endpoint operations implement create, destroy, send, trysend, sendto, trysendto, and poll.

## Control flow
Platform probe iterates child edge nodes and registers each edge. Edge registration sets up device state, parses device tree IPC or mailbox signaling, requests the interrupt, creates an rpmsg control device, and schedules channel scanning. The scan worker walks SMEM allocation tables, creates channels for packet-mode entries on the edge, and wakes endpoint waiters. The state worker registers rpmsg devices when remote state indicates opening or opened, and unregisters them when the remote closes. IRQ handling processes channel state flags, receive data, flow notifications, and schedules scan or state work as needed. Sending writes a packet header plus payload to the TX FIFO, waits if needed for space, updates flags, applies a write barrier, and signals the remote.

## Dependencies
The implementation depends on Qualcomm SMEM, mailbox or syscon/regmap IPC signaling, OF parsing, IRQs, workqueues, rpmsg core internals, and the rpmsg char/control helpers. It uses Linux wait queues, spinlocks, and memory barriers to coordinate shared-memory state.

## Integration points
The platform compatible is `qcom,smd`. Device tree child nodes describe SMD edges, optional channel bindings, and IPC signaling. The file integrates with rpmsg via `rpmsg_register_device()`, `rpmsg_unregister_device()`, `rpmsg_ctrldev_register_device()`, and endpoint ops consumed by rpmsg clients.

## Risks
The driver has many concurrency boundaries: IRQ paths inspect channel lists under locks, workqueues create and remove devices, and endpoint send paths sleep while waiting for FIFO space. Shared-memory flag ordering relies on `wmb()` calls. Channel FIFOs are assumed to be power-of-two sized because head/tail masking uses `fifo_size - 1`. Word-aligned channels reject unaligned payload sizes. The special `rpm_requests` state behavior is SoC-specific and can hide state-machine assumptions.

## Test and build signals
Build requires `CONFIG_RPMSG`, Qualcomm SMEM, and platform dependencies. Runtime signals include successful edge registration, creation of `rpmsg_ctrl` devices, discovery logs for new channels, successful open handshakes within one second, working send/receive over packet channels, and clean unregister with work cancellation and no dangling child rpmsg devices.
