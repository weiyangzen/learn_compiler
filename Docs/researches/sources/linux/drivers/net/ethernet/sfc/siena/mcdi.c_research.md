# Research: sources/linux/drivers/net/ethernet/sfc/siena/mcdi.c

## Purpose

This file implements the Siena driver's Management Controller to Driver Interface (MCDI) transport and many command wrappers built on top of it. It owns MCDI initialization and detach, synchronous and asynchronous RPC submission, event and polled completion handling, MC reboot/assertion recovery, proxy authorization waits, driver attach state, firmware/version/board queries, NVRAM and MTD helpers, WOL filters, RX queue flushes, and MCDI-triggered reset decisions.

## Important APIs/Data Structures

- `struct efx_mcdi_async_param` is the per-request async queue object. It stores the command, input/output lengths, quiet flag, completion callback, cookie, and an inline request/response buffer.
- `efx_siena_mcdi_init()`, `efx_siena_mcdi_detach()`, and `efx_siena_mcdi_fini()` allocate and release `efx->mcdi`, initialize locks/wait queues/timers, recover assertions, and register or unregister the driver with firmware.
- `efx_siena_mcdi_rpc()`, `efx_siena_mcdi_rpc_quiet()`, `efx_siena_mcdi_rpc_start()`, `efx_siena_mcdi_rpc_finish()`, and quiet finish variants expose the synchronous RPC path.
- `efx_siena_mcdi_rpc_async()` and `efx_siena_mcdi_rpc_async_quiet()` enqueue event-mode async commands and invoke `efx_mcdi_async_completer` exactly once on completion, cancellation, or timeout.
- `efx_siena_mcdi_mode_poll()`, `efx_siena_mcdi_mode_event()`, and `efx_siena_mcdi_flush_async()` switch completion policy and drain queued async work.
- Command-specific exported helpers include `efx_siena_mcdi_print_fwver()`, `efx_siena_mcdi_get_board_cfg()`, `efx_siena_mcdi_log_ctrl()`, NVRAM info/test helpers, assertion handling, reset, LED, WOL, RX flush, and MTD partition operations under `CONFIG_SFC_SIENA_MTD`.

## Control Flow

- Initialization allocates `struct efx_mcdi_data`, sets `MCDI_STATE_QUIESCENT` and `MCDI_MODE_POLL`, initializes the async queue and timeout timer, polls for stale reboot state, handles any stored MC assertion, then sends `MC_CMD_DRV_ATTACH` to mark the driver active.
- Request submission validates command support and payload size, rejects calls during another function's MC BIST or fail-fast mode, acquires the interface state with `cmpxchg`, formats an MCDI v1 or v2 header in `efx_mcdi_send_request()`, writes it through `efx->type->mcdi_request()`, and clears `new_epoch`.
- Completion in poll mode loops until shared memory reports a response or the 10 second timeout expires. Completion in event mode waits for `MCDI_EVENT_CODE_CMDDONE`, with a fallback poll if the wait times out but shared memory already contains a response.
- Response handling reads the MCDI header, validates the sequence number, maps raw MC errors to Linux errno with `efx_mcdi_errno()`, copies response data, logs non-quiet errors, detects reboot-like failures, and releases the interface unless it must wait for proxy authorization.
- Proxy authorization turns `MC_CMD_ERR_PROXY_PENDING` into `MCDI_STATE_PROXY_WAIT`, waits for `MCDI_EVENT_CODE_PROXY_RESPONSE`, then either retries the original command or releases the interface with an error.
- Async flow stores requests in `async_list`. If the interface is idle, the front request is sent immediately and protected by `async_timer`; completion removes the front entry, copies response data into its inline buffer, calls the completer in atomic context, frees the request, then starts the next queued async request.
- `efx_siena_mcdi_process_event()` dispatches MC events to MCDI completion, link changes, sensor events, PTP, flush drain accounting, SR-IOV FLR, proxy responses, reset scheduling, and DMA error handling.
- Specific command wrappers mostly build MCDI buffers with macros from `mcdi.h`, issue an RPC, validate minimum output length, extract fields, and map firmware-specific return values into Linux errors.

## Dependencies

- Includes `net_driver.h`, `nic.h`, `io.h`, `farch_regs.h`, and `mcdi_pcol.h` for NIC state, hardware callbacks, register/protocol fields, reset types, queue iteration, and MCDI command layouts.
- Relies on hardware-specific methods in `efx->type`, including `mcdi_request`, `mcdi_read_response`, `mcdi_poll_response`, `mcdi_poll_reboot`, optional `mcdi_reboot_detected`, `print_additional_fwver`, `sriov_flr`, and capability/version fields.
- Uses kernel synchronization and timing primitives: wait queues, spin locks, atomic compare/exchange, timers, jiffies, `udelay`, `usleep_range`, `schedule_timeout_uninterruptible`, and memory barriers.
- Optional behavior depends on `CONFIG_SFC_SIENA_MCDI_LOGGING` for request/response logging and `CONFIG_SFC_SIENA_MTD` for MTD-backed NVRAM read, erase, write, sync, and naming.

## Integration Points

- Probe and teardown paths call the init/detach/fini functions to establish firmware ownership and clean up the MCDI context.
- Other Siena driver modules consume the synchronous wrappers to query board state, configure logging, manage NVRAM, set LEDs, manage WOL filters, flush queues, and reset hardware.
- The event processing path is called from event queue handling and fans out into link, sensor, PTP, SR-IOV, queue drain, proxy, and reset subsystems.
- Reset handling integrates with `efx_siena_schedule_reset()` and maps MC failure, MC BIST, DMA error, datapath, world, and function reset cases into driver recovery flows.
- MTD integration uses `struct efx_mcdi_mtd_partition` and `mtd_info->priv` to translate kernel MTD operations into chunked MCDI NVRAM commands.

## Risks

- The MCDI interface is single-flight. Incorrect state transitions among `QUIESCENT`, `RUNNING_SYNC`, `RUNNING_ASYNC`, `PROXY_WAIT`, and `COMPLETED` can deadlock callers, start two commands at once, or lose wakeups.
- Event and timeout races are explicitly managed by sequence increments and `credits`; changes to that logic risk treating stale completions as current responses or reporting false mismatches.
- Async completers run in atomic contexts, including NAPI, timer, or event-disable paths, so callback users must not sleep and must tolerate `NULL` response buffers on cancellation.
- Proxy wait and MC reboot paths temporarily hold or bypass normal release behavior. Missing a release or wakeup would block all later MCDI traffic.
- Many wrappers assume firmware returns at least a minimum length. Short responses are converted to `-EIO`; callers must not trust partially filled output buffers after errors.
- NVRAM update operations are stateful through `part->updating`; erase/write without a later sync can leave firmware update sessions open, while long erase chunks are deliberately split to avoid RPC timeout.

## Test/Build Signals

- Build coverage requires `mcdi.c` to compile with the Siena driver and the optional `CONFIG_SFC_SIENA_MCDI_LOGGING` and `CONFIG_SFC_SIENA_MTD` branches when enabled.
- Probe-time signals include successful assertion handling, `MC_CMD_DRV_ATTACH`, primary-function flag detection, board configuration reads, and firmware version printing.
- Runtime RPC signals include successful command completion in both polled and event modes, correct timeout transition to `MCDI_MODE_FAIL`, and reset scheduling on MC reboot, assertion, BIST, DMA error, or MCDI timeout.
- Async validation should confirm one completer invocation per accepted async request across normal completion, event-mode shutdown via `efx_siena_mcdi_flush_async()`, and timer timeout.
- NVRAM/MTD tests should exercise chunked reads/writes, erase block iteration, update finish verification-result mapping, and `retlen` accounting on partial failure.
