# Research: sources/linux/drivers/scsi/fnic/vnic_scsi.h

## Purpose
This header defines the FNIC Fibre Channel/SCSI device-specific configuration block and valid parameter ranges.

## Important APIs/Data Structures
Constants define min/max/default values for WQ/RQ/copy-WQ counts, descriptor counts, FC timers, max data field size, FLOGI/PLOGI retries and timeouts, IO throttle, link/port down handling, LUNs per target, and queue depth fields. `struct vnic_fc_config` carries node/port WWNs, flags, queue sizes, retry/timer policy, data size, interrupt mode/timer, and queue-depth controls. `VFCF_*` flags advertise FCP error recovery, persistent binding, FIP support, and FC/FC-NVMe initiator/target capabilities.

## Control Flow
FNIC device initialization reads this block from the device-specific region via `vnic_dev_spec()` and validates/clamps fields against these ranges before configuring queues and FC transport behavior.

## Dependencies
It is consumed by FNIC top-level configuration code and depends only on fixed-size integer types from includers.

## Integration Points
The config controls vNIC queue allocation, libfc/libfcoe behavior, interrupt mode selection, and SCSI target/LUN exposure.

## Risks
Bad firmware-provided values can under- or over-size queues and timers unless callers validate against these constants. Capability flags influence advertised protocol roles and must match hardware support.

## Test/Build Signals
Builds validate struct field references. Runtime signals include successful FNIC probe, expected WWNs, configured queue depths, and stable login/timeouts under FC fabric events.
