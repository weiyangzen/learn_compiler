# Research: sources/linux/drivers/mailbox/mtk-vcp-mailbox.c

## Purpose
`mtk-vcp-mailbox.c` implements a one-channel MediaTek VCP mailbox controller, currently for MT8196. It sends and receives VCP IPI slot data through a shared register window and uses polled TX completion.

## Important APIs/data structures
`struct mtk_vcp_mbox` contains the embedded controller, MMIO base, device, register config, receive `struct mtk_ipi_info`, and single framework channel. `struct mtk_vcp_mbox_cfg` provides the `set_in` and `clr_out` offsets. Callbacks are `mtk_vcp_mbox_send_data`, `mtk_vcp_mbox_last_tx_done`, and `mtk_vcp_mbox_xlate`.

## Control flow
Probe allocates state, attaches `priv` as channel private data, allocates the receive message buffer, maps MMIO, loads match data, gets the IRQ, requests a threaded IRQ, and registers a single-channel polled controller. The xlate path accepts zero args and returns channel zero. Send validates the message buffer, checks the target IPI bit in `set_in`, bounds-checks `slot_ofs + len`, writes the message words into the slot, and sets the IPI bit. The IRQ thread reads outbound status, copies the full slot area into the receive buffer, calls `mbox_chan_received_data()` with `ipi_recv`, and clears the status.

## Dependencies
The driver depends on `linux/mailbox/mtk-vcp-mailbox.h` for `struct mtk_ipi_info` and slot sizing, OF platform matching, MMIO copy helpers, threaded IRQs, and mailbox controller APIs.

## Integration points
Clients use a single mailbox channel and pass `struct mtk_ipi_info` messages. Compatible `mediatek,mt8196-vcp-mbox` selects the register offsets.

## Risks
`last_tx_done()` reads `chan->active_req` as `struct mtk_ipi_info *`; invalid or stale active requests would break polling. `__iowrite32_copy()` length semantics must match the `len` field expected by the client. RX copies the entire slot region regardless of the individual IPI payload length.

## Test/build signals
Signals include valid zero-cell phandle binding, busy rejection when a bit is still set, bounds rejection for oversized slots, IRQ-thread RX callback with status, and poll completion after the set bit clears.
