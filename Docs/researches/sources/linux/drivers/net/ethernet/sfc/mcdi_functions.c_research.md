# Research: sources/linux/drivers/net/ethernet/sfc/mcdi_functions.c

## Purpose

`mcdi_functions.c` contains MCDI wrappers for firmware-managed datapath resources: virtual interfaces, event queues, TX queues, RX queues, DMA queue teardown, VI window stride decoding, and PF index discovery. It translates driver queue/buffer structures into `MC_CMD_*` initialization and finalization commands.

## Important APIs and Data Structures

- `efx_mcdi_alloc_vis()` and `efx_mcdi_free_vis()` allocate/free VI resources and report base/count to callers.
- `efx_mcdi_ev_probe()`, `efx_mcdi_ev_init()`, `efx_mcdi_ev_fini()`, and `efx_mcdi_ev_remove()` allocate event queue backing memory and initialize/finalize firmware event queues.
- `efx_mcdi_tx_init()`, `efx_mcdi_tx_fini()`, and `efx_mcdi_tx_remove()` manage TX queue firmware state and descriptor buffers.
- `efx_mcdi_rx_probe()`, `efx_mcdi_rx_init()`, `efx_mcdi_rx_fini()`, and `efx_mcdi_rx_remove()` do the same for RX queues.
- `efx_fini_dmaq()` finalizes all datapath queues and waits for firmware flush events to drain `efx->active_queues`.
- `efx_mcdi_window_mode_to_stride()` maps firmware VI window mode to byte stride.
- `efx_get_pf_index()` reads the current PF from `MC_CMD_GET_FUNCTION_INFO`.

## Control Flow

Probe functions allocate coherent driver buffers for event or descriptor rings. Init functions fill MCDI command buffers with queue size, instance IDs, target event queue, labels, owner/port IDs, flags, and the DMA address array for each buffer page. Event queue init supports legacy flags or v2 generic flags. TX queue init attempts to enable TSOv2 according to queue state, but retries without TSOv2 if firmware returns `-ENOSPC`. RX queue init enables prefix and timestamp flags, and uses EF100 buffer-size information when required.

Finalization sends `MC_CMD_FINI_*Q` commands quietly and ignores `-EALREADY`, since queues may already be gone. `efx_fini_dmaq()` skips MCDI writes during EEH recovery and handles MC reboot by zeroing `active_queues` when VIs must be reallocated. Otherwise it finalizes RX/TX queues across all channels, waits for flush events to decrement `active_queues`, and returns `-ETIMEDOUT` if any queues remain active.

## Dependencies

This file includes `net_driver.h`, `efx.h`, `nic.h`, `mcdi_functions.h`, `mcdi.h`, and `mcdi_pcol.h`. It depends on core MCDI RPC helpers, NIC buffer allocation/free helpers, queue/channel iteration macros, DMA addresses stored in queue buffers, queue type flags, `efx->vport_id`, `efx->state`, `efx->flush_wq`, and firmware command layouts for VI, EVQ, TXQ, RXQ, and function-info operations.

## Integration Points

These functions are called from NIC bring-up and teardown paths when allocating VIs and pushing queue state to firmware. They connect the driver's channel/TX/RX abstractions to firmware queue instances and event delivery. `efx_fini_dmaq()` integrates with `efx_mcdi_process_event()` because queue flush events drive `active_queues` toward zero. RSS/filter code indirectly depends on successful VI and queue allocation because filters target DMA queue IDs.

## Risks

Queue initialization depends on correct page-count calculation from buffer length and `EFX_BUF_SIZE`; malformed lengths would produce incorrect DMA address arrays. TX offload flags contain hardware/firmware compatibility subtleties, especially the TSOv2 retry and checksum flag combination. RX init logs a warning on failure but returns void, so callers need separate failure handling if initialization cannot be tolerated. Finalization can time out if flush events are lost or `active_queues` accounting is wrong. `efx_mcdi_window_mode_to_stride()` treats unknown firmware window modes as fatal `-EIO`.

## Test and Build Signals

Runtime signals include successful VI allocation/free, event queue initialization with v1 and v2 modes, TX queue init with and without TSOv2 resource exhaustion, RX queue init on EF100 and non-EF100 revisions, clean queue finalization with matching flush events, EEH recovery paths that avoid MCDI writes, and correct PF index reporting. Build coverage should include all queue structures and command layouts referenced by `MC_CMD_INIT_*` and `MC_CMD_FINI_*`.
