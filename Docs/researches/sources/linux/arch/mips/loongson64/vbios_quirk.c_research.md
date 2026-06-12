# Research: sources/linux/arch/mips/loongson64/vbios_quirk.c

## Purpose
- Installs a PCI fixup that attaches a shadowed VBIOS ROM resource to certain ATI VGA devices on Loongson64 systems.

## Important APIs/Data Structures
- `pci_fixup_video()` checks `pdev->resource[PCI_ROM_RESOURCE]`, disables the ROM, releases the old resource if needed, and replaces it with a fixed shadow ROM region from `loongson_sysconf.vgabios_addr`.
- `DECLARE_PCI_FIXUP_CLASS_HEADER(...)` binds the quirk to ATI VGA class devices with device ID `0x9615`.

## Control Flow
- The quirk exits early if the ROM resource already exists or firmware did not supply a VBIOS address; otherwise it rewrites the ROM resource metadata and logs the result.

## Dependencies
- Depends on the PCI fixup framework and the VBIOS address captured in `env.c` from firmware tables.

## Integration Points
- Helps generic VGA or PCI ROM consumers find a usable BIOS image on systems where the ROM is only shadowed by firmware.

## Risks
- It is intentionally narrow to avoid over-applying the quirk, but incorrect resource replacement could still confuse PCI ROM handling.

## Test/Build Signals
- With `CONFIG_PCI_QUIRKS`, a useful signal is the log line advertising the shadowed ROM resource on the targeted ATI VGA device.
