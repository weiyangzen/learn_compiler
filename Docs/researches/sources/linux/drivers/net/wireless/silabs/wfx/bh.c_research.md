# Research: sources/linux/drivers/net/wireless/silabs/wfx/bh.c

## Purpose
`bh.c` implements the WFX interrupt bottom half. It wakes the chip, drains transmit work, reads incoming HIF messages, tracks firmware input buffers, and releases the chip back to low-power state.

## Important APIs/Data Structures
Public functions are `wfx_bh_register()`, `wfx_bh_unregister()`, `wfx_bh_request_rx()`, `wfx_bh_request_tx()`, and `wfx_bh_poll_irq()`. It operates on `struct wfx_hif` fields in `wfx_dev`: work item, control-register completion, sequence counters, and TX buffer count.

## Control Flow
IRQ handlers call `wfx_bh_request_rx()`, which reads the control register, stores it atomically, completes `ctrl_ready`, and queues work. `bh_work()` wakes the device, repeatedly sends pending HIF requests or TX frames, reads indicated RX messages, acknowledges SDIO-side errors by touching CONFIG, and releases the wake GPIO when no TX buffers are active.

## Dependencies
It depends on GPIO wake control, mac80211 SKBs, `hwio` register/data access, HIF IDs, RX dispatch through `wfx_handle_rx()`, and queued TX retrieval through `wfx_tx_queues_get()`.

## Integration Points
This is the transport scheduler between bus IRQs, HIF command serialization, data TX queues, and HIF RX dispatch.

## Risks
Lost or duplicated control-register state can stall RX. TX buffer accounting must match confirmations, including multi-TX confirmations. Wake GPIO timing differs by firmware API version, and polling during normal IRQ operation can mask device interrupts.

## Test/Build Signals
Signals include probe startup indication, TX confirmations freeing buffers, RX frames reaching mac80211, no sequence-number warnings during traffic, successful scan/association, and no BH work left running during removal.
