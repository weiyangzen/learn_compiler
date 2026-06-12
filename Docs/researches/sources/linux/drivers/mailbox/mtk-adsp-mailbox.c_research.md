# Research: sources/linux/drivers/mailbox/mtk-adsp-mailbox.c

## Purpose
`mtk-adsp-mailbox.c` implements a one-channel MediaTek ADSP mailbox controller for SoCs such as MT8186 and MT8195. It uses set/clear registers to signal inbound and outbound commands and provides polled TX completion.

## Important APIs/data structures
`struct mtk_adsp_mbox_priv` contains the device, embedded controller, mapped mailbox registers, and variant configuration. `struct mtk_adsp_mbox_cfg` provides register offsets for `set_in`, `set_out`, `clr_in`, and `clr_out`. Mailbox callbacks are `mtk_adsp_mbox_send_data`, `mtk_adsp_mbox_startup`, `mtk_adsp_mbox_shutdown`, `mtk_adsp_mbox_last_tx_done`, and `mtk_adsp_mbox_xlate`.

## Control flow
Probe allocates the private object and a single framework channel, maps MMIO, loads match data, gets the IRQ, requests a threaded IRQ, and registers a one-channel controller with `txdone_poll = true`. The xlate function ignores mailbox specifier content and returns the only channel. Startup and shutdown clear both inbound and outbound command registers. Sending writes the first `u32` from the client message to the configured `set_in` register. `last_tx_done()` polls until `set_in` reads zero. The top-half IRQ reads `set_out`, writes it to `clr_out`, and wakes the threaded handler, which calls `mbox_chan_received_data(chan, NULL)`.

## Dependencies
This driver depends on OF platform matching, MediaTek-specific register layout data, threaded IRQs, MMIO accessors, and the mailbox controller framework.

## Integration points
It integrates with clients as a single mailbox channel and reports received events without payload data. Compatible strings choose the register offsets: `mediatek,mt8186-adsp-mbox` and `mediatek,mt8195-adsp-mbox`.

## Risks
The send path assumes the message pointer is a valid `u32 *`. RX callback carries no command data, so clients must infer or read state elsewhere. The xlate callback does not reject unexpected args, making binding validation dependent on DT schema rather than this code.

## Test/build signals
Signals include successful match-data selection, one-channel registration, IRQ wake/thread execution, command registers clearing on startup/shutdown, and framework polling completing once `set_in` clears.
