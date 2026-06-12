# Research: sources/linux/drivers/s390/block/dasd_3990_erp.c

## Purpose

This file implements 3990/ECKD DASD error recovery procedure handling. It builds and manages ERP request chains around failed `struct dasd_ccw_req` objects, interprets 24-byte and 32-byte sense data, selects recovery actions, retries requests, switches paths, blocks queues while waiting for device state changes, and eventually posts the original request as done or failed.

The code is specific to the ECKD discipline and 3990-style controller sense semantics. It also contains support for SIM logging, PAV alias retry fallback to a base device, diagnostic control commands, and path error accounting for interface/channel control checks.

## Important APIs/Data Structures

- `struct dasd_ccw_req`: the central request/ERP object. Important fields used here include `refers`, `status`, `function`, `retries`, `flags`, `startdev`, `memdev`, `block`, `cpaddr`, `cpmode`, `irb`, `lpm`, `expires`, and timing fields.
- `struct dasd_device`: supplies queue state, default retries, feature flags, path state, timers, and `cdev` for locking and logging.
- `struct DCTL_data`: packed payload for Diagnostic Control commands used by `dasd_3990_erp_DCTL()`.
- Sense data bytes and masks from `dasd_eckd.h`: the file dispatches on bits such as command reject, intervention required, equipment check, data check, environmental data, no-record-found, file protected, and 32-byte action codes.
- Exported/externally used functions in this file include `dasd_3990_erp_action()`, `dasd_3990_erp_postaction()`, and `dasd_3990_erp_handle_sim()`.

## Control Flow

The main entry point is `dasd_3990_erp_action(cqr)`. It first handles successful completion that arrived through ERP by marking the request done. Otherwise it checks whether the current failure matches an already active ERP in the chain via `dasd_3990_erp_in_erp()`. A matching ERP is processed by `dasd_3990_erp_handle_match_erp()`, which frees completed ERP heads, retries the matching ERP, updates special ERP state, or calls `dasd_3990_erp_further_erp()` when retries are exhausted.

For a new failure, `dasd_3990_erp_additional_erp()` allocates a new ERP head through `dasd_3990_erp_add_erp()`. Command mode requests normally get a NOOP/TIC retry program, transport mode requests get a copied TCW with a fresh TSB, and PSF requests reuse their command program. The new ERP is then inspected by `dasd_3990_erp_inspect()`.

`dasd_3990_erp_inspect()` first checks whether the failed I/O ran on a PAV alias. Alias failures are redirected to the base device with `dasd_eckd_reset_ccw_to_base_io()`, and some dynamic PAV mapping failures cause alias removal plus device reload. If no alias handling applies, the function fetches sense data and dispatches to control-check handling, 24-byte sense inspection, or 32-byte sense inspection.

The 24-byte path dispatches by sense bits to handlers such as command reject, intervention required, bus-out parity, equipment check, data check, invalid format, no-record-found, and file-protected. These handlers either fail immediately, set retry counts, block queues, choose alternate paths, or chain a Diagnostic Control command.

The 32-byte path logs SIM records when present, then distinguishes compound program action codes from single action codes. Compound handling proceeds through retry, alternate path, code-specific actions, and configuration-dependent handling. Single action codes include fatal errors, intervention required, logging required, action 1B write restart construction, state-change pending, and busy handling.

`dasd_3990_erp_postaction()` unwinds a completed ERP chain. Successful ERPs are freed until the original request is reached and marked done; failed ERPs propagate failure to the original request.

## Dependencies

- Kernel primitives: timers, spin locks, atomics, list handling, DMA address conversion, TOD clock, and panic/logging APIs.
- DASD core helpers from `dasd_int.h`: ERP allocation/freeing, timers, queue/block scheduling, sense extraction, request status constants, path state helpers, and device stop bits.
- ECKD helpers and constants from `dasd_eckd.h`: CCW opcodes, sense masks, DE/LO/PFX structures, path masks, and alias/reset helpers.
- s390 channel structures and status helpers such as SCSW, IRB, path masks, TCW/TSB, and CCW command construction.

## Integration Points

- Called by the ECKD discipline as its ERP action/postaction implementation.
- Interacts with PAV alias management through `dasd_alias_remove_device()` and with reload logic through `dasd_reload_device()`.
- Updates per-path operational masks and IFCC accounting, which are exposed through path-related device attributes in the devmap layer.
- Uses DASD core queue timers and stop bits to pause I/O while waiting for state-change or intervention interrupts.
- Uses ECKD command programs directly when constructing retry, TIC, Diagnostic Control, Define Extent, and Locate Record recovery requests.

## Risks

- ERP chains are pointer-linked through `refers`; incorrect freeing or chain mutation can lose the original request or corrupt queue state.
- Several handlers depend on exact sense byte interpretation. A wrong byte/mask can produce retries where failure is required, or failure where recovery is possible.
- Queue blocking and timer behavior must be balanced with interrupt-driven wakeups; errors can cause long stalls or aggressive retry loops.
- `dasd_3990_erp_data_check()` and the 32-byte invalid-data case panic because the driver cannot safely report possibly bad data to applications.
- Path auto-disable must avoid disabling the last path, and its accounting depends on valid `lpum` to path-position conversion.
- Action 1B restart handling builds DE/LO/TIC programs from sense data and original CCWs; transport mode and imprecise-ending cases are intentionally limited to simpler retry behavior.

## Test/Build Signals

- Build coverage should include s390 DASD ECKD support so this file compiles with `dasd_int.h` and `dasd_eckd.h` definitions.
- Runtime signals are kernel device logs, DBF events, ERPLOG output, path mask changes, and request status transitions from `NEED_ERP` through `FILLED`, `DONE`, or `FAILED`.
- Useful fault-injection scenarios include command reject, intervention required, state-change pending, busy, IFCC/CCC path errors, alias-device failures, and exhausted retry paths.
- Regression checks should verify that ERP allocation failure either retries later or fails the request, that completed ERP chains free intermediate requests, and that alias retries return to the base device without leaving stale alias scheduling state.
