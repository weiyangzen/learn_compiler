# Research: sources/linux/drivers/scsi/snic/snic_disc.c

## Purpose
This file implements firmware target discovery for `snic`. It sends report-target requests, consumes target lists from firmware, creates Linux device-model target objects, triggers SCSI scans, and removes all targets on teardown.

## Important APIs/Data Structures
Important functions are `snic_disc_init()`, `snic_disc_start()`, `snic_report_tgt_cmpl_handler()`, `snic_handle_tgt_disc()`, `snic_tgt_dev_release()`, `snic_tgt_del_all()`, and `snic_tgt_scsi_abort_io()` integration. It uses `struct snic_disc`, `struct snic_tgt`, `struct snic_tgt_id`, `struct snic_report_tgts`, and `struct snic_req_info`.

## Control Flow
Discovery starts by marking `SNIC_DISC_PENDING` and queuing a report-target request with a DMA response buffer. Completion decodes target count, stores response buffer ownership in `disc.rtgt_info`, queues target-discovery work, unmaps the response buffer, and releases the untagged request without freeing the target list buffer. Workqueue processing creates or updates each target, registers it with `device_add()`, marks it online, assigns a SCSI target ID, and queues `scsi_scan_target()`. Teardown blocks targets, aborts pending I/O, removes SCSI targets, deletes devices, and drops references.

## Dependencies
The file depends on firmware request formats, request allocation/queueing, DMA mapping, Linux device model, SCSI scanning/removal helpers, global event workqueue, and host locking. It includes `snic_disc.h`, `snic.h`, and `snic_io.h`.

## Integration Points
`snic_main.c` initializes discovery structures and starts discovery after the host becomes online. Firmware completion dispatch calls `snic_report_tgt_cmpl_handler()` for report-target completions. SCSI queuecommand and error recovery use discovered `snic_tgt` objects.

## Risks
The source contains a duplicated assignment `tgt->tdata.typ = le16_to_cpu(tgtid->tgt_type);`, which is harmless but a source-quality signal. Discovery restart logic drops the current response buffer and restarts if another request arrived while pending. Target device lifecycle depends on matching `device_add()`, `device_del()`, and `put_device()` with list removal under host lock.

## Test/Build Signals
Runtime signals are successful report-target request completion, target device creation under the host, SCSI scanning for discovered targets, restart behavior when discovery is requested while pending, and clean target removal during driver unbind.
