# Research: sources/linux/sound/soc/intel/atom/sst/sst_acpi.c

## Purpose
This file implements ACPI enumeration for Baytrail/Cherrytrail SST LPE devices. It selects machine/platform data, maps ACPI resources into the shared SST context, registers companion platform devices, and initializes the SST core.

## Important APIs/Data Structures
- Static `sst_info`, `sst_ipc_info`, `sst_lib_dnld_info`, and `sst_res_info` instances describe firmware parsing, IPC offsets, library region, and ACPI resource layout.
- `byt_rvp_platform_data` and `chv_platform_data` provide platform info for Baytrail and Cherryview.
- `sst_platform_get_resources()` maps IRAM, DRAM, SHIM, mailbox, DDR, and IRQ from ACPI resources.
- `sst_acpi_probe()` selects the driver through Intel DSP policy, finds an ASoC machine, creates platform and machine devices, fills firmware/resource data, and starts SST core initialization.
- `sst_acpi_remove()` cleans the SST context.

## Control Flow
Probe matches ACPI ID, verifies SST should bind, finds a matching machine, chooses BYT/CHV platform data, handles special `LPE0F28` resource layout or parses numeric ACPI IDs, allocates the SST context, registers the Atom platform and machine platform devices, maps resources, initializes the SST context, configures runtime PM, and stores driver data. Remove calls the common cleanup path.

## Dependencies
The file depends on ACPI, platform device APIs, Intel DSP selection helpers, ASoC ACPI machine matching, Intel SoC quirks, `sst-mfld-platform.h`, and `sst.h`.

## Integration Points
It is built as `snd-intel-sst-acpi.o`. It creates the `"sst-mfld-platform"` platform device consumed by `sst-mfld-platform-pcm.c` and a machine driver device from `mach->drv_name`. It feeds firmware filenames and resource indices into the common SST core.

## Risks
It mutates global/static platform data resource pointers for BYTCR and `LPE0F28`, so probe ordering and multiple devices would be fragile. The `LPE0F28` resource patch rewrites resource boundaries in-place. Error paths after registering companion platform devices do not visibly unregister earlier created devices in this file. Resource indices differ across BIOS variants and are easy to misconfigure.

## Test/Build Signals
Build requires `CONFIG_SND_SST_ATOM_HIFI2_PLATFORM_ACPI`. Runtime signals include ACPI match for `LPE0F28`, `80860F28`, or `808622A8`, successful machine match, resource map logs for LPE/IRAM/DRAM/SHIM/mailbox/DDR, valid IRQ, firmware load, and platform/machine device creation.
