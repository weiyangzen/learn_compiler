# Research: sources/linux/drivers/spi/spi-intel-pci.c

## Purpose
PCI frontend for the Intel PCH/PCU SPI flash controller core in `spi-intel.c`. It matches Intel SPI PCI functions, maps BAR0, supplies boardinfo, and exposes a PCI-specific write-protect disable callback.

## Important APIs/Data Structures
- `intel_spi_pci_ids[]` maps many Intel PCI device IDs to `bxt_info` or `cnl_info`.
- `struct intel_spi_boardinfo` instances select `INTEL_SPI_BXT` or `INTEL_SPI_CNL` and provide `set_writeable`.
- `intel_spi_pci_set_writeable()` manipulates PCI config register `BCR` bit `BCR_WPD`.
- Calls shared `intel_spi_probe()` declared in `spi-intel.h`.

## Control Flow
- `intel_spi_pci_probe()` enables the PCI device with `pcim_enable_device()`, copies static boardinfo into devm memory, stores the PCI device in `info->data`, maps BAR0 via `pcim_iomap_region()`, and calls `intel_spi_probe()`.
- When the core's `writeable` module parameter requests write access, the boardinfo callback can set `BCR_WPD` and report whether BIOS write protection was disabled.
- Driver registration uses `module_pci_driver()` with sysfs attribute groups supplied by the shared core.

## Dependencies
- Depends on PCI core, module support, shared `spi-intel.c` core, and platform data types from `linux/platform_data/x86/spi-intel.h` through `spi-intel.h`.
- Requires PCI BAR0 to contain the Intel SPI MMIO register block.

## Integration Points
- Registers PCI driver named `intel-spi`.
- Shares `intel_spi_groups` sysfs attributes from the core for protected/locked/BIOS-locked status.
- Hands off all SPI controller and flash-device creation to `intel_spi_probe()`.

## Risks
- The write-protect disable path writes chipset config space and is gated only by the core module parameter and board callback.
- Device-ID to controller-type mapping must stay accurate; a wrong type changes register offsets and sequencer capabilities.
- The probe relies on BAR0 mapping with `KBUILD_MODNAME` ownership; missing or conflicting regions fail before core setup.

## Test/Build Signals
- Build requires PCI and the Intel SPI core object.
- Probe tests should validate each ID class maps to the intended boardinfo, BAR0 mapping succeeds, and shared sysfs groups appear.
- Runtime tests should cover read-only default behavior and explicit `writeable=1` behavior on hardware where BCR is writable.
