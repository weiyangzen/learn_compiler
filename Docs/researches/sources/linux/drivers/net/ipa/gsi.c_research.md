# Research: sources/linux/drivers/net/ipa/gsi.c

## Purpose

This file implements the IPA Generic Software Interface runtime. It owns GSI register programming, channel and event-ring allocation, DMA ring management, interrupt handling, NAPI polling, channel start/stop/reset/suspend/resume operations, modem generic commands, and the setup/teardown split between early initialization and firmware-ready hardware setup.

## Important APIs/Data Structures

- Public entry points include `gsi_init()`, `gsi_exit()`, `gsi_setup()`, `gsi_teardown()`, `gsi_channel_start()`, `gsi_channel_stop()`, `gsi_channel_reset()`, `gsi_channel_suspend()`, `gsi_channel_resume()`, `gsi_suspend()`, `gsi_resume()`, `gsi_modem_channel_flow_control()`, and `gsi_channel_tre_max()`.
- `struct gsi_event` is the 16-byte event-ring element produced by hardware to report completed TREs.
- `union gsi_channel_scratch` and `struct gsi_channel_scratch_gpi` encode protocol-specific GPI channel scratch register content.
- `struct gsi_ring`, `struct gsi_channel`, `struct gsi_evt_ring`, and `struct gsi` are defined in `gsi.h` but are primarily managed here.
- Interrupt masks are cached in `type_enabled_bitmap` and `ieob_enabled_bitmap`; event-ring allocation is tracked by `event_bitmap`; v4.2 modem channel workarounds use `modem_channel_bitmap`.

## Control Flow

- Early initialization starts in `gsi_init()`: validate build assumptions, set the device/version, allocate a dummy netdev for NAPI contexts, initialize completion state, map GSI registers through `gsi_reg_init()`, look up the IRQ, and initialize channels from `struct ipa_gsi_endpoint_data`.
- Per-channel initialization validates endpoint data in `gsi_channel_data_valid()`, allocates an event-ring id and ring, allocates a TRE ring, initializes transaction tracking with `gsi_channel_trans_init()`, and initializes command payload pools for the AP command TX channel.
- Hardware setup starts in `gsi_setup()` after firmware is ready. It checks `GSI_STATUS`, requests the IRQ, discovers supported channel/event counts, clears the error log, enables interrupts, allocates/programs event rings and channels, registers NAPI pollers, and optionally allocates modem channels via generic commands for the v4.2 workaround.
- Channel lifecycle calls are serialized with `gsi->mutex`. Start enables NAPI and IEOB interrupts before issuing a start command; stop quiesces transactions, issues stop with retry handling, then disables completion interrupts and NAPI; reset issues hardware reset, reprograms the channel, resets the TRE index, and cancels pending transactions.
- Interrupt flow enters `gsi_isr()`, dispatches by pending GSI interrupt type, and handles command completions, global errors, GP_INT1 generic-command results, IEOB completion notifications, and general errors. IEOB handling disables per-event-ring completion interrupts and schedules NAPI.
- NAPI polling calls `gsi_channel_poll()`, which repeatedly retrieves completed transactions, lets `gsi_trans_complete()` finish DMA/unwind callbacks, and re-enables IEOB interrupts when the poll completes.

## Dependencies

This file depends on Linux IRQ, DMA coherent memory, completion, mutex, NAPI, netdevice, and platform-device APIs. It uses `gsi_reg.h` and `reg.h` for versioned register offsets and field encoding, `gsi_trans.h`/`gsi_private.h` for transaction state transitions, `ipa_data.h` for endpoint data, `ipa_gsi.h` for callbacks into the IPA endpoint layer, and `ipa_version.h` for version-specific behavior.

## Integration Points

`ipa_main`/setup code calls `gsi_init()` before hardware readiness and `gsi_setup()` after GSI firmware is enabled. IPA endpoint code calls channel start/stop/reset/suspend/resume and receives TX queued/completed callbacks through `ipa_gsi_channel_tx_queued()` and `ipa_gsi_channel_tx_completed()`. `gsi_trans.c` calls `gsi_channel_doorbell()` and `gsi_channel_update()` while this file calls transaction state helpers when events arrive. The register layer provides version-specific register maps, while platform data provides endpoint/channel topology.

## Risks

GSI command completion relies on interrupts and a single shared completion/result field, so missed IRQ masking or concurrent commands would cause timeouts or wrong results. Ring indices deliberately use modulo ring counts; off-by-one errors can map events to the wrong transaction. IEOB interrupt handling disables interrupts while NAPI drains completions, so incomplete re-enable paths can stall traffic. v4.2 modem channel allocation and v4.11+ flow-control retries are version-specific and easy to regress. Reset cancellation must coordinate with transaction queues to avoid leaked or double-completed transactions.

## Test/Build Signals

Build signals include `BUILD_BUG_ON()` checks for 16-byte ring elements and successful linkage with `gsi_reg`, `gsi_trans`, and IPA endpoint callbacks. Probe-time signals include successful `"gsi"` memory mapping, IRQ lookup/request, hardware enabled status, HW_PARAM channel/event discovery, ring allocation, and channel setup. Runtime signals include channel start/stop success, NAPI completion polling, TX queued/completed accounting callbacks, absence of interrupt flood logs, and successful modem generic commands where required.
