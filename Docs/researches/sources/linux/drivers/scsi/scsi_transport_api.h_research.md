# Research: sources/linux/drivers/scsi/scsi_transport_api.h

## Purpose

`scsi_transport_api.h` provides a minimal internal transport-facing declaration for scheduling SCSI error handling on a host.

## Important APIs/data structures

- `scsi_schedule_eh(struct Scsi_Host *shost)`: declared function that schedules error handling for the given SCSI host.

## Control flow

The header has no executable control flow. It allows transport code to call `scsi_schedule_eh()` without importing broader private SCSI headers.

## Dependencies

The declaration depends on `struct Scsi_Host` being declared by the including translation unit or an earlier included SCSI host header. This header intentionally keeps its dependency surface small.

## Integration points

Transport implementations can include this header when they need to trigger SCSI mid-layer error handling. The declaration complements the richer private APIs in `scsi_priv.h` but exposes only the single transport-relevant function.

## Risks

Because the header is intentionally narrow, adding more declarations here would expand the transport/mid-layer coupling. Users must include the proper host type declarations before or alongside this header to avoid incomplete type build issues.

## Test/build signals

The main signal is successful compilation of transport code that calls `scsi_schedule_eh()`. Link coverage must ensure the implementation of `scsi_schedule_eh()` is present in the SCSI core build.
