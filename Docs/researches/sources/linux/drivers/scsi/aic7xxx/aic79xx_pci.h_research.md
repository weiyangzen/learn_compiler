# Research: sources/linux/drivers/scsi/aic7xxx/aic79xx_pci.h

## Purpose

This header centralizes the 64-bit encoded PCI and subsystem identifiers used to recognize AIC79xx-family controllers. It provides masks for exact and generic matching plus constants for specific Adaptec, Dell OEM, and HP OEM boards.

## Important APIs/Data Structures

- `ID_ALL_MASK`, `ID_DEV_VENDOR_MASK`, and generic masks define how much of the composed device/vendor/subdevice/subvendor ID must match.
- `ID_ALL_IROC_MASK` and `ID_9005_GENERIC_IROC_MASK` support matching while ignoring HostRAID/IROC encoding bits.
- `ID_AIC7901`, `ID_AIC7901A`, `ID_AIC7902`, and board-specific `ID_AHA_*` constants identify supported adapters.

## Control Flow

The header has no executable control flow. Its constants are consumed by PCI ID tables in `aic79xx_osm_pci.c` and by the core identity table and matching logic in `aic79xx_pci.c`.

## Dependencies

The constants assume the ID composition format used by `ahd_compose_id`: low 16 bits are subsystem vendor, then subsystem device, vendor, and device in the high 16 bits. It depends on consumers applying the appropriate masks.

## Integration Points

Linux PCI module autoloading uses constants from this header in `ahd_linux_pci_id_table`. Core product matching uses the same constants to select descriptions and setup callbacks in `ahd_pci_ident_table`.

## Risks

Incorrect constants or masks would cause missed probes, false matches, or the wrong chip setup callback. Generic masks intentionally accept families of devices, so they must remain ordered after exact matches in consumer tables.

## Test/Build Signals

Build coverage confirms constants are visible to both PCI source files. Runtime signals include expected modalias/device-table matching and correct attachment logs for exact OEM boards and generic AIC7901/AIC7902 devices.
