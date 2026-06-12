# Research: sources/linux/include/scsi/scsi_driver.h

## Purpose
`scsi_driver.h` defines the upper-level SCSI device driver wrapper around the Linux device model. It is the interface for drivers that bind to `struct scsi_device` instances.

## Important APIs/Data Structures
- `struct scsi_driver` embeds `struct device_driver` and supplies probe, remove, shutdown, resume, rescan, command initialization, command uninitialization, completion, EH action, and EH reset callbacks.
- `to_scsi_driver()` converts from generic driver to SCSI driver.
- `scsi_register_driver()` and `scsi_unregister_driver()` register/unregister upper-level drivers.
- `scsi_register_interface()` and `scsi_unregister_interface()` expose class interfaces.
- `scsi_cmd_to_driver()` maps a SCSI command to the bound upper-level driver, excluding passthrough-command use.

## Control Flow
The Linux driver core binds a `scsi_driver` to SCSI device objects through probe/remove. For commands owned by an upper-level driver, initialization and completion callbacks can prepare and finish request handling. EH callbacks let the upper-level driver participate in recovery decisions.

## Dependencies
The header depends on Linux device and block types plus `scsi_cmnd.h`.

## Integration Points
It connects SCSI disk/tape/ROM/generic-style drivers to the SCSI midlayer device model. The command-to-driver helper links an active `scsi_cmnd` back to the upper-level driver bound to the device.

## Risks
`scsi_cmd_to_driver()` assumes a real bound device driver and must not be used for passthrough commands. Upper-level command lifecycle callbacks must match midlayer expectations or commands can leak state across requests.

## Test/Build Signals
Build signals include upper-level SCSI drivers registering through this interface. Runtime signals include probe/remove binding, command init/uninit pairing, completion callbacks, rescan handling, and EH participation.
