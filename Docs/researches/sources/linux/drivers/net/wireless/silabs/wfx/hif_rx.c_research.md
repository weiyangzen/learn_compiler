# Research: sources/linux/drivers/net/wireless/silabs/wfx/hif_rx.c

## Purpose
`hif_rx.c` dispatches chip-to-host HIF confirmations and indications to the appropriate WFX subsystems.

## Important APIs/Data Structures
The public entry is `wfx_handle_rx()`. Handler tables map HIF IDs to confirmation, startup, wakeup, scan complete, PM complete, event, generic, error, exception, TX confirm, and multi-TX confirm callbacks. Generic command confirmations complete `wdev->hif_cmd.done`.

## Control Flow
BH passes an SKB containing a complete HIF message. RX data indications are handed to `wfx_hif_receive_indication()` and then `wfx_rx_cb()` with SKB ownership transferred. Matching synchronous confirmations copy reply data, set command status, and complete waiters. Other indications update scan completions, PM completions, stats, beacon loss work, RSSI events, suspend/resume TX, or chip-frozen state.

## Dependencies
It depends on SKBs, WFX core state, scan/sta/data RX helpers, HIF command definitions, completions, and firmware status/error IDs.

## Integration Points
This file links the transport BH to all higher-level firmware event consumers.

## Risks
Request/confirmation matching relies on the command mutex and HIF ID equality. Wrong SKB ownership handling can double-free or leak RX frames. Error and exception indications freeze the chip, affecting all TX flush behavior.

## Test/Build Signals
Signals include command round-trip completions, scan-complete callbacks, TX confirmations, startup indication during probe, RX frame delivery, and clear logs on injected firmware errors.
