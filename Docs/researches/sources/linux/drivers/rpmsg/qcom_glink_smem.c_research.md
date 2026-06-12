# Research: sources/linux/drivers/rpmsg/qcom_glink_smem.c

## Purpose
This file implements the Qualcomm GLINK SMEM transport. It exposes GLINK native pipe callbacks backed by Qualcomm SMEM descriptor and FIFO items, and provides exported register/unregister helpers for parent drivers that create GLINK edges.

## Important APIs and data structures
The central structures are `struct qcom_glink_smem` and `struct glink_smem_pipe`. `qcom_glink_smem` owns the child `struct device`, IRQ, mailbox channel, remote PID, and native GLINK handle. `glink_smem_pipe` embeds `struct qcom_glink_pipe` and stores little-endian descriptor pointers plus FIFO storage. Public APIs are `qcom_glink_smem_register()` and `qcom_glink_smem_unregister()`. Pipe operations include RX availability, peek, advance, TX availability, write, and kick.

## Control flow
Registration allocates a child device, reads `qcom,remote-pid`, allocates or locates the SMEM descriptor item, maps descriptor words into TX/RX head and tail pointers, allocates the TX FIFO, lazily acquires the RX FIFO on first RX availability check, requests an IRQ, obtains a mailbox channel, assigns pipe callbacks, resets initial indices, calls `qcom_glink_native_probe()` with `GLINK_FEATURE_INTENT_REUSE`, enables the IRQ, and returns the transport object. The IRQ handler dispatches into `qcom_glink_native_rx()`. Unregister disables the IRQ, removes native GLINK, frees the mailbox, and unregisters the child device.

## Dependencies
The driver depends on Qualcomm SMEM APIs, mailbox APIs, OF parsing, IRQ support, and the generic GLINK native implementation. It includes `<linux/rpmsg/qcom_glink.h>` for the public GLINK SMEM interface and `qcom_glink_native.h` for pipe contracts.

## Integration points
This file is not a standalone platform driver; it is a library-like transport used by other Qualcomm remoteproc or edge drivers. SMEM item IDs `478`, `479`, and `480` define the descriptor and FIFO backing. The mailbox kick is the outbound interrupt path, and the requested IRQ is the inbound notification path.

## Risks
The RX FIFO is acquired lazily, so early RX paths must tolerate a missing FIFO and return zero available bytes until SMEM is ready. Ring-buffer calculations assume descriptor head and tail values remain within FIFO length. `glink_smem_tx_avail()` reserves space for FIFO-full detection and read notification commands; changing those constants risks deadlock or overwrite. The write path aligns the head to 8 bytes and uses `wmb()` before publishing it, so ordering is important for remote visibility.

## Test and build signals
Build signals include successful compilation with Qualcomm SMEM and GLINK support. Runtime signals include child device registration, descriptor size exactly 32 bytes, successful allocation or reuse of SMEM FIFO items, mailbox acquisition, no "failed to acquire RX fifo handle" messages, and successful GLINK channel enumeration through the native layer.
