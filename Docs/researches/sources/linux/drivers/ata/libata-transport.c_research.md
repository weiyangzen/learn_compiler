# Research: sources/linux/drivers/ata/libata-transport.c

## Purpose
`libata-transport.c` implements libata’s transport-class and sysfs integration. It models ATA topology in the driver core as `ata_port`, `ata_link`, and `ata_device` transport objects, publishes attributes for those objects, and exports the `scsi_transport_template` used when libata registers SCSI hosts.

## Important APIs/Data Structures
- Lifecycle entry points: `ata_tport_add()`, `ata_tport_delete()`, `ata_tlink_add()`, `ata_tlink_delete()`, `libata_transport_init()`, `libata_transport_exit()`.
- Exported transport template: `ata_scsi_transportt`, which supplies `.eh_strategy_handler`, `.user_scan`, and host attribute bindings.
- Attribute containers and classes: `ata_port_class`, `ata_link_class`, `ata_dev_class`, plus `ata_link_attr_cont` and `ata_dev_attr_cont`.
- Sysfs attribute groups:
  - Port attributes: `nr_pmp_links`, `idle_irq`, `port_no`.
  - Link attributes: `hw_sata_spd_limit`, `sata_spd_limit`, `sata_spd`.
  - Device attributes: `class`, `pio_mode`, `dma_mode`, `xfer_mode`, `spdn_cnt`, `ering`, `id`, `gscr`, `trim`.
- Helper data tables `ata_class_names`, `ata_err_names`, and `ata_xfer_names` drive string conversion for attributes.
- Key embedded devices are `ap->tdev`, `link->tdev`, and `ata_dev->tdev`.

## Control Flow
- Module init registers three transport classes, then registers the transport containers that bind sysfs attribute groups to devices matching port/link/device transport objects.
- `ata_tport_add()` initializes `ap->tdev`, sets device type (regular ATA port or SAS-hosted ATA port), binds ACPI state, enables runtime PM bookkeeping, adds the port transport device, and then recursively adds the host link and its devices.
- `ata_tlink_add()` initializes the link transport device under the port transport device, registers it, and then iterates all `struct ata_device` instances on the link to create child transport devices with `ata_tdev_add()`.
- Removal is the inverse: device children are deleted first, then link, then port, matching topology ownership.
- Sysfs show methods read libata state directly from the transport parent objects and format strings or binary-ish dumps such as identify words, PMP GSCR contents, and the device error ring.
- `ata_port_classify()` wraps `ata_dev_classify()` to add human-readable logging based on the same device-class name table used for sysfs.

## Dependencies
- Uses the generic SCSI transport infrastructure (`scsi_transport.h`, transport classes, attribute containers).
- Consumes libata core structures and helpers such as `ata_ering_map()`, `sata_spd_string()`, `ata_acpi_bind_port()`, `ata_acpi_bind_dev()`, and `ata_scsi_error()` / `ata_scsi_user_scan()`.
- Relies on PM runtime helpers and driver-core device lifetime primitives.

## Integration Points
- `libata-scsi.c` attaches each `Scsi_Host` to `ata_scsi_transportt`, so the transport template defined here is the public SCSI-facing registration object for libata hosts.
- `ata_tport_add()` / `ata_tlink_add()` are part of host and PMP discovery flows in libata core, allowing new links/devices to appear in sysfs as topology changes.
- ACPI binding hooks connect the transport objects to power-management code and to features such as ZPODD notification handling.
- User space tools inspect the attributes exported here to read negotiated link speed, transfer modes, identify data, TRIM mode, and device error history.

## Risks
- The code manages nested driver-core objects manually. Error unwinding must remain exact or partial registration can leak transport devices or leave inconsistent sysfs trees.
- Sysfs dumps expose raw identify and GSCR data; formatting bugs could truncate, overrun, or misrepresent device state used by diagnostics.
- Matching logic for attribute containers depends on release-function identity. Refactors that change release wiring without updating match helpers would silently detach sysfs attributes.
- Runtime PM is intentionally enabled but forbidden on port transport devices. Changes here need to preserve ordering assumptions with SCSI-device consumer links created in `libata-scsi.c`.

## Test/Build Signals
- Build-time signals include successful registration of transport classes and linkage of exported `ata_scsi_transportt` into libata host registration.
- Runtime signals include sysfs nodes appearing under `ata_port`, `ata_link`, and `ata_device`, with meaningful values for link speed, transfer modes, trim mode, and error-ring history.
- Hotplug/PMP scenarios are important tests because they exercise add/delete ordering across nested transport devices.
- User-triggered scans through the SCSI transport template should invoke `ata_scsi_user_scan()` correctly, confirming the template integration remains intact.
