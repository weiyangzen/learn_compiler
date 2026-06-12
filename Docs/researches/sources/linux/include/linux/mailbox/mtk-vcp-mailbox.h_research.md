# Research: sources/linux/include/linux/mailbox/mtk-vcp-mailbox.h

## Purpose
Defines the mailbox message descriptor shared between MediaTek VCP IPC code and the `mtk-vcp-mailbox` driver. It is a small hardware-facing ABI wrapper for shared-buffer messages, slot offsets, and interrupt status.

## Important APIs/Data Structures
- `MTK_VCP_MBOX_SLOT_MAX_SIZE` caps the maximum mailbox slot payload size at `0x100`.
- `struct mtk_ipi_info` contains the message pointer, length, logical id, signal index, slot offset, and RX interrupt status.

## Control Flow
IPC code prepares an `mtk_ipi_info`, including the shared buffer location and message length, and passes it to the mailbox layer. The mailbox driver interprets `index` and `slot_ofs` to signal hardware and records incoming interrupt state in `irq_status` for RX processing.

## Dependencies
The header relies on kernel integer typedefs such as `u32`; it intentionally has no explicit include, so users must already have suitable Linux types visible through their include chain.

## Integration Points
This is the data contract between MediaTek VCP IPC clients and the VCP mailbox transport. It complements the generic mailbox framework but exposes MediaTek-specific slot and signal metadata.

## Risks
Length must stay within the slot size expected by hardware and driver code. `id` is explicitly not hardware-significant, so using it as a routing key in low-level mailbox code would be incorrect. Stale `irq_status` can confuse receive-path diagnostics.

## Test/Build Signals
Compile coverage comes from MediaTek VCP mailbox and IPC drivers. Runtime signals include successful IPI delivery, correct interrupt decoding, and no payload truncation around the 256-byte slot boundary.
