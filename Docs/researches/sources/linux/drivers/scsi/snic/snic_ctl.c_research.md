# Research: sources/linux/drivers/scsi/snic/snic_ctl.c

## Purpose
This file handles non-SCSI-control flows for the `snic` adapter: link-event work, firmware version exchange, and synchronous retrieval of firmware limits/capabilities used to tune the SCSI host.

## Important APIs/Data Structures
Important functions are `snic_handle_link()`, `snic_queue_exch_ver_req()`, `snic_io_exch_ver_cmpl_handler()`, and `snic_get_conf()`. It uses `struct snic_fw_info`, `struct snic_exch_ver_req`, `struct snic_exch_ver_rsp`, untagged `struct snic_req_info`, and the common firmware header helpers.

## Control Flow
`snic_get_conf()` installs a stack completion in `snic->fwinfo.wait`, waits briefly for hardware resource setup, queues exchange-version requests up to three times, and waits for a firmware completion to populate `fwinfo`. The completion handler decodes the firmware response, updates firmware version, HBA ID, max concurrent I/O, max SGs, max I/O size, max targets, and I/O timeout, adjusts host SG table, queue depth, and sector limits, completes the waiter, and releases the untagged request. Link work reads notification-buffer link status for non-DAS transports.

## Dependencies
The file depends on request allocation and untagged request management from `snic_io.c`, firmware formats from `snic_fwint.h`, queue posting from `snic_queue_wq_desc()`, and notification APIs from `vnic_dev.c`.

## Integration Points
`snic_main.c` calls `snic_get_conf()` after queues and interrupts are enabled but before registering the host online. Firmware completion dispatch in `snic_scsi.c` calls `snic_io_exch_ver_cmpl_handler()` for `SNIC_RSP_EXCH_VER_CMPL`.

## Risks
`snic_handle_link()` currently contains `SNIC_ASSERT_NOT_IMPL(1)` for non-DAS link events, so link-event handling is intentionally incomplete. Version parsing rejects malformed `SNIC_DRV_VERSION`; a zero encoded version prevents configuration success. Untagged request cleanup must race safely with remove paths.

## Test/Build Signals
Runtime signals include successful exchange-version completion within retry limits, populated `fwinfo`, adjusted SCSI host limits, and correct behavior when firmware ignores or delays the exchange request. Link-event tests should account for the not-implemented assertion path.
