# Research: sources/linux/drivers/net/ethernet/sfc/mcdi.c

## Purpose

`mcdi.c` implements the Solarflare/Xilinx SFC Management Controller Driver Interface transport and a broad set of management-command helpers. It serializes MCDI requests per NIC, builds v1/v2 command headers, sends requests through the NIC type operations, waits for poll or event completions, decodes firmware errors into Linux errors, handles management-controller reboot/assertion events, and exposes higher-level helpers for firmware version, board configuration, NVRAM, reset, wake-on-LAN, workarounds, privilege masks, and MTD-backed firmware update flows.

## Important APIs and Data Structures

- `struct efx_mcdi_async_param` is the private queued async request record. It stores command id, input/output lengths, quiet logging policy, completer callback, cookie, and an inline request/response buffer.
- `efx_mcdi_init()`, `efx_mcdi_detach()`, and `efx_mcdi_fini()` allocate, attach, detach, and release `struct efx_mcdi_data` and its `struct efx_mcdi_iface`.
- `efx_mcdi_rpc()`, `efx_mcdi_rpc_quiet()`, `efx_mcdi_rpc_start()`, `efx_mcdi_rpc_finish()`, and `efx_mcdi_rpc_async()` are the core public transaction APIs.
- `efx_mcdi_process_event()` dispatches MCDI event queue messages, including command completion, reboot, BIST, sensor, link, PTP, and flush notifications.
- Helpers such as `efx_mcdi_get_board_cfg()`, `efx_mcdi_nvram_info()`, `efx_mcdi_nvram_update_finish()`, and `efx_mcdi_reset()` package specific `MC_CMD_*` protocol calls using the MCDI buffer macros from `mcdi.h`.

## Control Flow

Initialization allocates `efx->mcdi`, sets wait queues, spinlocks, async queue and timer state, polls for any prior MC reboot, marks a new epoch, reads and clears any assertion state, then sends `MC_CMD_DRV_ATTACH`. The transaction path begins in `efx_mcdi_rpc_start()`, validates command version and input length, fails fast if MC BIST or MCDI failure mode is active, atomically acquires the interface as `MCDI_STATE_RUNNING_SYNC`, and calls `efx_mcdi_send_request()`. Request sending increments the sequence number under `iface_lock`, builds either a v1 header or v2 extension header, optionally requests event completion, logs if enabled, and delegates the physical write to `efx->type->mcdi_request()`.

Completion is either polled by `efx_mcdi_poll()` or event-driven by `efx_mcdi_ev_cpl()`. Both paths read response metadata with `efx_mcdi_read_response_header()`, validate the sequence number, map raw MC errors via `efx_mcdi_errno()`, and store response length/error metadata in `struct efx_mcdi_iface`. `_efx_mcdi_rpc_finish()` then copies response bytes, reports command errors unless quiet, recognizes MC reboot errors and schedules reset, handles proxy authorization by moving to `MCDI_STATE_PROXY_WAIT`, and releases the interface. If proxy approval arrives, `_efx_mcdi_rpc()` retries the original command.

Async calls allocate an `efx_mcdi_async_param`, queue it under `async_lock`, and start immediately if the interface is quiescent in event mode. `efx_mcdi_complete_async()` consumes the queue head on event completion or timer timeout, copies any response, calls the completer exactly once, frees the parameter, and releases the interface so the next async request may run.

Event handling uses `MCDI_EVENT_CODE_*` to route command completions, link/sensor/PTP notifications, queue flush events, DMA errors, proxy responses, MC reboot/BADASSERT, and BIST. Death/BIST handlers abort proxy waits, complete any synchronous waiter with failure, set `new_epoch`, and schedule the appropriate reset.

## Dependencies

This file includes `net_driver.h`, `nic.h`, `io.h`, and `mcdi_pcol.h`. It depends on NIC type callbacks such as `mcdi_request`, `mcdi_read_response`, `mcdi_poll_response`, `mcdi_poll_reboot`, `mcdi_reboot_detected`, `check_caps`, and optional firmware-version printers. It uses Linux wait queues, spinlocks, timers, jiffies, PCI reset, network logging helpers, MTD types under `CONFIG_SFC_MTD`, and protocol layout constants from `mcdi_pcol.h`.

## Integration Points

The file is the central management-command service for other SFC driver modules. Filter/RSS code, queue setup, monitor code, link/mac/PTP logic, reset handling, board probing, firmware update, and WoL setup all call these MCDI RPC APIs. It also integrates with event processing from architecture-specific event loops through `efx_mcdi_process_event()`, and with MTD by translating MTD read/erase/write/sync operations to NVRAM MCDI commands.

## Risks

The highest-risk areas are state-machine races around sync, async, proxy wait, timeout, and reboot handling. Sequence-number credits intentionally tolerate completions for abandoned requests; incorrect accounting could mask real mismatches or log false errors. Poll/event mode switching is deliberately lockless in some paths and relies on barriers from state transitions. Response length checks are uneven because many helpers validate minimum lengths while lower-level copyout can truncate. NVRAM update completion maps firmware verification codes to Linux errors, so unsupported or new firmware codes fall back to `-EIO`. MTD erase/write paths rely on callers to sync/finish updates after setting `part->updating`.

## Test and Build Signals

Useful build signals are coverage of `CONFIG_SFC_MCDI_LOGGING`, `CONFIG_SFC_MTD`, and normal non-MTD builds, since conditional paths allocate logging buffers or expose MTD functions. Runtime signals include successful `MC_CMD_DRV_ATTACH`, firmware-version read, board configuration read, queue allocation/reset sequences, MCDI timeout recovery via FLR, proxy authorization retry behavior, MC reboot/BADASSERT event handling, and NVRAM update verify results. Error-path tests should exercise short MCDI responses, `-EIO` reboot responses, async timeout, `MC_CMD_ERR_PROXY_PENDING`, and `-EALREADY` handling in cleanup commands.
