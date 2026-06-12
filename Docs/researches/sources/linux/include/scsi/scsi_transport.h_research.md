# Research: sources/linux/include/scsi/scsi_transport.h

## Purpose
`scsi_transport.h` defines the generic SCSI transport template used by protocol-specific transports to attach host, target, and device attributes to the SCSI object model.

## Important APIs/Data Structures
- `struct scsi_transport_template` contains transport containers for host, target, and device attributes; optional `user_scan`; extension sizes and private offsets; a host workqueue flag; and an optional EH strategy override.
- `scsi_transport_reserve_target()` and `scsi_transport_reserve_device()` reserve driver-private storage after transport-private target/device storage.
- `scsi_transport_target_data()` and `scsi_transport_device_data()` return the reserved driver-private tail areas.
- `scsi_init_limits()` initializes queue limits for a host.

## Control Flow
A protocol transport allocates/fills a transport template, sets extension sizes, and attaches it to a `Scsi_Host`. During target/device allocation, the SCSI core allocates tail storage sized by the template. Drivers can then access their reserved area through the inline helpers.

## Dependencies
The header depends on Linux transport class, block queue limits, bug checks, and SCSI host/device definitions.

## Integration Points
FC, iSCSI, SAS, SPI, and SRP transport headers all produce or consume `struct scsi_transport_template`. It is the generic foundation for sysfs transport attributes and transport-aware EH behavior.

## Risks
Reserve helpers must be called only once and before allocation; they `BUG_ON()` if offsets are already set. Incorrect size/offset calculations corrupt transport or driver-private storage. EH strategy overrides affect global host recovery behavior.

## Test/Build Signals
Build signals include each transport class attaching templates. Runtime signals include correct sysfs attribute containers, successful target/device private-data access, user-triggered scans, and optional host workqueue creation.
