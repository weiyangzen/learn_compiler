# Research: sources/linux/sound/soc/intel/atom/sst/sst_pci.c

## Purpose
This file implements PCI enumeration for Intel SST LPE devices, mapping PCI BAR resources into the shared SST driver context and binding the common core to PCI device IDs.

## Important APIs/Data Structures
- `sst_platform_get_resources()` requests PCI regions and maps DDR, SHIM, mailbox SRAM, IRAM, and DRAM BARs.
- `intel_sst_probe()` allocates and initializes `intel_sst_drv`, sets platform data, IRQ, firmware name, maps resources, and configures runtime PM.
- `intel_sst_remove()` cleans up the SST context and PCI reference.
- `intel_sst_ids[]` matches `PCI_DEVICE_ID_INTEL_SST_TNG`.
- `sst_driver` is the PCI driver with optional PM ops.

## Control Flow
Probe allocates a common SST context, derives firmware name from device ID, initializes the common SST context, enables the PCI device, maps resources, stores driver data, and enables runtime PM. Resource mapping verifies Merrifield DDR relocation against platform library info before mapping DDR. Remove runs common cleanup and releases the PCI device reference.

## Dependencies
The file depends on PCI managed resource APIs, firmware naming conventions, platform data provided in `pci->dev.platform_data`, `sst-mfld-platform.h`, and `sst.h`.

## Integration Points
It is built as `snd-intel-sst-pci.o`. It shares the SST core object with ACPI enumeration. The common context eventually registers the DSP with `sst-mfld-platform-pcm.c` through `sst_register()`.

## Risks
The probe ordering calls `sst_context_init()` before `pcim_enable_device()` and `sst_platform_get_resources()`, while common init requests IRQ and firmware using fields normally populated by resource mapping; this ordering is a major integration risk unless legacy platform setup guarantees the fields earlier. Platform data must contain `lib_info` for TNG. The driver only lists one PCI ID.

## Test/Build Signals
Build requires `CONFIG_SND_SST_ATOM_HIFI2_PLATFORM_PCI`. Runtime signals include PCI probe for SST_TNG, successful BAR mapping, DDR relocation match, firmware load, IRQ operation, and runtime PM setup. Probe failures around firmware, IRQ, or unmapped resources indicate ordering/platform-data problems.
