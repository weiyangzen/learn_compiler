# Research: sources/linux/drivers/spi/spi-intel.h

## Purpose
Private shared header for Intel PCH/PCU SPI flash frontends. It exposes the core probe function and sysfs attribute groups to PCI and platform adapter drivers.

## Important APIs/Data Structures
- Includes `linux/platform_data/x86/spi-intel.h`, which defines `struct intel_spi_boardinfo` and controller type data used by the core.
- Declares `extern const struct attribute_group *intel_spi_groups[]`.
- Declares `int intel_spi_probe(struct device *dev, void __iomem *base, const struct intel_spi_boardinfo *info);`.

## Control Flow
- No runtime control flow exists in this header.
- Frontend drivers include it, obtain MMIO and boardinfo, then call `intel_spi_probe()`.
- Frontends attach `intel_spi_groups` to their device driver declarations so the core's read-only state attributes are visible.

## Dependencies
- Depends on platform-data definitions for Intel SPI board information.
- Requires users to include kernel declarations for `struct device` and `void __iomem` through their own include chain.

## Integration Points
- Bridges `spi-intel-pci.c` and `spi-intel-platform.c` to `spi-intel.c`.
- Keeps the exported core API small: one probe function and one sysfs group array.

## Risks
- The header does not encode ownership or lifetime rules for `base` and `info`; frontends must provide valid devm/pcim-managed objects that outlive the core controller.
- Any signature change in `intel_spi_probe()` requires synchronized updates across all frontends.

## Test/Build Signals
- Header build coverage comes from compiling PCI and platform Intel SPI frontends with the core.
- Link-time signals verify that `intel_spi_probe` and `intel_spi_groups` are exported by `spi-intel.c`.
