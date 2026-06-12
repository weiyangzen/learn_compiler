# Research: sources/linux/drivers/scsi/snic/snic_disc.h

## Purpose
This header defines `snic` target discovery state and target device objects. It connects firmware-reported target IDs to Linux device model objects and SCSI target scanning/removal workflows.

## Important APIs/Data Structures
`struct snic_disc` tracks target list, discovery state, mutex, outstanding discovery count, next SCSI target ID, report-target response storage, timeout work, and callback. `struct snic_tgt` represents a discovered target with Linux `struct device`, scan/delete work items, firmware target ID, SCSI target ID, state, flags, and private type data. Inline helpers convert between devices, SCSI targets, and `struct snic_tgt`.

## Control Flow
The public discovery flow is `snic_disc_init()`, `snic_disc_start()`, completion handling through `snic_report_tgt_cmpl_handler()`, queued processing in `snic_handle_tgt_disc()`, and teardown through `snic_disc_term()` plus `snic_tgt_del_all()`. SCSI command admission uses `snic_tgt_chkready()` to reject offline targets.

## Dependencies
The header depends on `snic_fwint.h` for firmware target types and request structures, Linux lists, mutex/workqueue/device APIs via including files, and SCSI target/device abstractions.

## Integration Points
`snic_main.c` embeds `struct snic_disc`, initializes target/discovery work, and starts discovery after probe. `snic_scsi.c` uses `starget_to_tgt()` and readiness checks for I/O and error handling. `snic_disc.c` implements the exported functions.

## Risks
Device conversion helpers rely on `dev->release == snic_tgt_dev_release` to distinguish snic targets. Discovery state mixes a mutex with host-lock-protected target-list updates, so lock ordering must stay consistent. `struct snic_tgt_priv.name` is declared as an array of pointers, which is unusual for a fixed-length name field.

## Test/Build Signals
Build signals are prototype consistency with `snic_disc.c`. Runtime signals include successful report-target processing, device_add/scsi_scan_target behavior, target deletion through workqueues, and no I/O admitted for offline/deleting targets.
