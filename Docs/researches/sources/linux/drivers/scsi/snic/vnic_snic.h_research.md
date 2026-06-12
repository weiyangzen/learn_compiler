# Research: sources/linux/drivers/scsi/snic/vnic_snic.h

## Purpose
This header defines snic-specific vNIC configuration limits and the device-specific SCSI configuration structure. It is the compact contract between the snic driver and firmware for queue sizing, throttling, port-down behavior, LUN fanout, interrupt moderation, transport type, and host identity.

## Important APIs/data structures
The file provides min/max constants for `wq_enet_desc_count`, `maxdatafieldsize`, `io_throttle_count`, `port_down_timeout`, `port_down_io_retries`, and `luns_per_tgt`. These bounds document valid device configuration ranges.

`struct vnic_snic_config` contains `flags`, work-queue descriptor count, I/O throttle count, port-down timeout and retry count, LUNs per target, maximum data field size, interrupt timer value/type, transport type, and hardware ID.

## Control flow
There is no direct control flow. Probe or configuration code reads a device-specific region into `struct vnic_snic_config`, validates values against the provided ranges, then uses those fields to size queues, configure interrupts, set SCSI throttles, and derive transport behavior.

## Dependencies
The header depends only on kernel fixed-width integer types supplied by including code. Semantically it depends on snic firmware publishing configuration in the same packed field order and on other snic modules consuming the validated settings.

## Integration points
The structure integrates the generic vNIC resource model with SCSI-specific driver policy. Queue allocation should consume `wq_enet_desc_count`; interrupt setup should consume `intr_timer` and `intr_timer_type`; SCSI host setup should consume throttle, LUN, maximum data field, and transport fields.

## Risks
The structure lacks explicit packing annotations, so it relies on natural kernel ABI layout matching firmware expectations. Values outside the min/max constants can produce undersized queues, excessive outstanding I/O, bad timeout behavior, or invalid SCSI target enumeration if callers do not clamp or reject them.

## Test/build signals
Build validation is successful inclusion by snic configuration/probe code. Runtime signals include sane logged or observed queue depth, interrupt timer, maximum data field size, LUN-per-target behavior, and port-down retry policy. Negative tests should cover firmware-provided values below minimums and above maximums.
