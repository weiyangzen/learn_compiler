# Research: sources/linux/drivers/usb/storage/scsiglue.h

## Purpose
`scsiglue.h` declares the usb-storage SCSI glue APIs exported by `scsiglue.c`. It is the local interface for reset reporting, host-template initialization, and the shared invalid-CDB sense buffer.

## Important APIs/Data Structures
- Declares `usb_stor_report_device_reset(struct us_data *us)`.
- Declares `usb_stor_report_bus_reset(struct us_data *us)`.
- Declares `usb_stor_host_template_init(struct scsi_host_template *sht, const char *name, struct module *owner)`.
- Declares `usb_stor_sense_invalidCDB[18]`.

## Control Flow
- The header has no runtime control flow.
- It enables subdrivers to initialize their SCSI host template before probe registration.

## Dependencies
- Depends on declarations for `struct us_data`, `struct scsi_host_template`, and `struct module` being visible to includers.
- Paired with `scsiglue.c`, which implements and exports the declared symbols.

## Integration Points
- Included by multiple usb-storage subdrivers so they can declare per-module host templates and call common initialization through the module registration macro.
- The reset reporting declarations are available for transport layers that perform resets outside the SCSI error-handler call path.
- The invalid-CDB sense buffer supports common command rejection behavior.

## Risks
- The header does not include the definitions for referenced structs, so include ordering can matter.
- Any change to the host-template initializer signature would require coordinated updates across subdrivers.
- The global sense buffer is mutable by type, so consumers should treat it as read-only despite the non-const declaration.

## Test/Build Signals
- Successful compilation of subdrivers that include this header validates the declarations.
- Link success confirms that `scsiglue.c` exports the reset/reporting helpers and sense buffer.
