# Research: sources/linux/drivers/scsi/qla2xxx/qla_bsg.c

## Purpose

`qla_bsg.c` implements qla2xxx Fibre Channel BSG request handling. It supports ELS and CT passthrough, a large set of QLogic vendor-specific management commands, asynchronous SRB completion for firmware IOCB-backed requests, synchronous mailbox/flash/SFP/statistics helpers, and BSG timeout abort handling.

## Important APIs/Data Structures

- Entry points: `qla24xx_bsg_request()`, `qla24xx_bsg_timeout()`, `qla2x00_bsg_job_done()`, `qla2x00_bsg_sp_free()`, `qla24xx_fcp_prio_cfg_valid()`, and `qla2x00_mailbox_passthru()`.
- Dispatcher: `qla2x00_process_vendor_specific()` switches on `vendor_cmd[0]` values from `qla_bsg.h`.
- ELS/CT paths: `qla2x00_process_els()`, `qla2x00_process_ct()`, and `qla24xx_calc_ct_iocbs()`.
- Loopback paths: `qla81xx_reset_loopback_mode()`, `qla81xx_set_loopback_mode()`, and `qla2x00_process_loopback()`.
- 84xx paths: `qla84xx_reset()`, `qla84xx_updatefw()`, and `qla84xx_mgmt_cmd()`.
- Flash/FRU/I2C paths: `qla2x00_optrom_setup()`, `qla2x00_read_optrom()`, `qla2x00_update_optrom()`, `qla2x00_update_fru_versions()`, `qla2x00_read_fru_status()`, `qla2x00_write_fru_status()`, `qla2x00_write_i2c()`, and `qla2x00_read_i2c()`.
- Diagnostics/statistics paths: bidirectional IOCB diagnostics, FX00 management, SerDes operations, flash update capabilities, BBCR data, private stats, D_Port diagnostics v1/v2, flash image status, driver attributes, host stats, target stats, and host port management.
- Timeout support: `qla_bsg_found()` scans outstanding commands in queue pairs, aborts matching BSG SRBs, waits for completion, and may finish the BSG request with `-ENXIO`.

## Control Flow

- `qla24xx_bsg_request()` initializes reply length state, resolves `vha` from either rport or host BSG context, blocks most requests when the port is isolated, chip is down, or driver is being removed, then dispatches by BSG message code.
- ELS passthrough validates host online state, FWI2 capability, and single-SG limits, maps request/reply DMA buffers, creates or reuses an `fc_port`, allocates an SRB, and starts firmware work asynchronously through `qla2x00_start_sp()`.
- CT passthrough maps request/reply DMA buffers, selects a firmware loop ID from CT preamble values, creates a temporary `fc_port`, computes required IOCBs from DSD count, and starts an asynchronous SRB.
- Vendor-specific commands either complete synchronously with `bsg_job_done()` or submit asynchronous SRBs. Flash, I2C, stats, D_Port, mailbox, and driver-attribute commands mostly copy data to/from SG payloads and call mailbox/firmware helper functions.
- Loopback processing maps SG buffers, allocates coherent request/reply buffers, chooses echo versus loopback mode based on topology/options, adjusts 81xx/8031/8044 port config when needed, copies results back, and appends mailbox status plus command-sent metadata to the BSG reply.
- Completion flow for asynchronous SRBs calls `qla2x00_bsg_job_done()`, drops the SRB reference, reports `result` and received payload length, and completes any timeout waiter.
- Free flow in `qla2x00_bsg_sp_free()` unmaps DMA or frees remap pools according to SRB type, schedules temporary `fc_port` freeing where needed, and releases the SRB.
- Timeout flow logs the timeout, marks PCI EEH busy if registers are inaccessible, searches base and additional queue pairs, aborts matching firmware commands, waits up to an R_A_TOV-derived interval, and completes the job if firmware does not return it.

## Dependencies

- Local includes: `qla_def.h`, `qla_gbl.h`, and Linux `bsg-lib.h`.
- ABI dependency: `qla_bsg.h` provides command IDs and payload structures included indirectly through driver headers.
- Kernel facilities: FC BSG request/reply objects, SCSI hosts/rports, scatter-gather copying, DMA mapping/coherent allocation, DMA pools, workqueues, completions, krefs, spinlocks, mutexes, vmalloc, and PCI channel status.
- Driver dependencies include adapter capability macros, `ha->isp_ops`, SRB allocation/start/release helpers, mailbox helpers, flash/SFP helpers, statistics helpers, EDIF handlers, target/session helpers, queue-pair maps, and firmware-specific operations.

## Integration Points

- `qla_attr.c` registers `qla24xx_bsg_request()` and `qla24xx_bsg_timeout()` in the FC transport templates.
- Firmware IOCB integration occurs through SRB types such as `SRB_ELS_CMD_RPT`, `SRB_ELS_CMD_HST`, `SRB_CT_CMD`, `SRB_BIDI_CMD`, and `SRB_FXIOCB_BCMD`.
- User-space management tools integrate through FC BSG message codes and QLogic vendor command IDs.
- Flash and persistent configuration management integrate with the same `ha->optrom_mutex`, `optrom_state`, and `optrom_buffer` model also used by sysfs flash access.
- EDIF integration is explicit through `qla_edif_process_els()` and `qla_edif_app_mgmt()`.
- NVMe/FC and target statistics integration is indirect through host/target stats commands and FC rport lookup.

## Risks

- DMA mapping and unmapping paths are complex and vary by SRB type; error paths must avoid both leaks and double unmaps.
- Some synchronous commands return success at the SCSI/BSG transport layer while encoding failure in `vendor_rsp[0]`; callers must not rely only on `bsg_reply->result`.
- Several handlers copy fixed-size structs from SG payloads and depend on earlier payload length checks; any missing check can read incomplete user input.
- Flash update, mailbox passthrough, SerDes writes, loopback, host-port management, and image validation can affect live hardware state, so capability and state checks are critical.
- `qla2xxx_find_rport()` dereferences `fcport->rport` while walking `vp_fcports`; stale or null rport pointers would be hazardous if list state changes unexpectedly.
- The target-stats path contains a visibly duplicated `if (response_len > bsg_job->reply_payload.payload_len)` line, suggesting review is needed around that bounds-check block.
- Timeout handling releases locks before abort completion and later rechecks the outstanding command slot; this is necessary but race-prone if command ownership changes concurrently.

## Test/Build Signals

- Build signals: `qla_bsg.o` must link into `qla2xxx.o`, resolve all vendor handler helpers, and match the FC transport template function signatures.
- Request tests should cover `FC_BSG_RPT_ELS`, `FC_BSG_HST_ELS_NOLOGIN`, `FC_BSG_HST_CT`, and `FC_BSG_HST_VENDOR` dispatch, including unsupported message codes.
- Vendor tests should cover representative commands from each family: loopback, flash read/update, FCP priority config, FRU/I2C, SerDes, D_Port diagnostics, stats, host-port management, mailbox passthrough, and image validation.
- Error-path tests should exercise offline host, chip-down, isolated port, PCI offline, unsupported adapter family, payload length mismatch, SG mapping failure, allocation failure, firmware/mailbox failure, and timeout abort.
- Runtime signals include correct `reply_payload_rcv_len`, correct `vendor_rsp[0]`, no DMA API warnings, no leaked temporary `fc_port` objects, and BSG jobs completed exactly once.

