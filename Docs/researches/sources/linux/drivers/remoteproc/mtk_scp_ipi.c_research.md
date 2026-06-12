# Research: sources/linux/drivers/remoteproc/mtk_scp_ipi.c

## Purpose
This file implements the exported MediaTek SCP inter-processor interrupt API. It lets client drivers register and unregister IPI handlers, copy data safely into SCP SRAM, lock per-IPI descriptors, and send messages from the application processor to SCP with optional ACK waiting.

## Important APIs/data structures
The exported functions are `scp_ipi_register()`, `scp_ipi_unregister()`, `scp_memcpy_aligned()`, `scp_ipi_lock()`, `scp_ipi_unlock()`, and `scp_ipi_send()`. They operate on `struct mtk_scp`, `struct scp_ipi_desc`, `struct mtk_share_obj`, and SoC-specific register fields from `struct mtk_scp_of_data`.

## Control flow
Registration validates the SCP pointer, IPI id, and handler, then stores handler state under the per-id mutex. Unregister clears those fields under the same lock. `scp_memcpy_aligned()` handles partial leading and trailing words so AP writes to SCP SRAM are word-safe. Send enables the SCP clock, serializes via `send_lock`, waits for the host-to-SCP register to become idle, copies the payload into the shared send buffer, writes length and id, clears the ack flag, triggers the SoC-specific interrupt bit, optionally waits for an ACK wakeup, then unlocks and disables the clock.

## Dependencies
The implementation depends on the common SCP structures in `mtk_common.h`, I/O accessors, clock APIs, `readl_poll_timeout_atomic()`, waitqueues, and the public `linux/remoteproc/mtk_scp.h` API contract.

## Integration points
`mtk_scp.c` calls the register/unregister functions for `SCP_IPI_INIT` and exposes rpmsg callbacks that use `scp_ipi_send()`. SCP IRQ handling in `mtk_scp.c` sets `ipi_id_ack[id]` and wakes `ack_wq`, completing the optional wait in this file.

## Risks
`scp_ipi_send()` rejects reserved IDs and oversized buffers, but assumes `scp->send_buf` and SoC data are initialized by firmware parsing. ACK waiting depends on the remote firmware replying with the same IPI id. The aligned copy helper may write extra bytes within the surrounding 32-bit words by design, so buffers must be placed where that is safe.

## Test/build signals
Build signals are exported-symbol consistency with MediaTek SCP clients. Runtime signals include successful IPI handler registration, no timeout waiting for host-to-SCP idle, correct payload delivery, ACK wakeups within the caller-provided timeout, and no clock-enable failures around sends.
