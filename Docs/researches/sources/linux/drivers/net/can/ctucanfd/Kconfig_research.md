# Research: sources/linux/drivers/net/can/ctucanfd/Kconfig

## Purpose
This Kconfig file declares configuration symbols for the CTU CAN FD IP core drivers. It separates the common core support from PCI/PCIe and platform integrations.

## Important APIs/data structures
- `CAN_CTUCANFD` enables the base CTU CAN FD IP support, visible mainly under `COMPILE_TEST`.
- `CAN_CTUCANFD_PCI` depends on `PCI` and selects the common CTU core.
- `CAN_CTUCANFD_PLATFORM` depends on `HAS_IOMEM && OF` and selects the common CTU core.

## Control flow
There is no runtime control flow. Kconfig selection determines which objects the Makefile builds and whether bus wrappers can depend on the shared `ctucanfd_base.o` implementation.

## Dependencies
- PCI support is required for `CAN_CTUCANFD_PCI`.
- Device-tree-capable MMIO support is required for `CAN_CTUCANFD_PLATFORM`.
- Both transport drivers select `CAN_CTUCANFD`.

## Integration points
- The Makefile consumes these symbols to build `ctucanfd.o`, `ctucanfd_pci.o`, and `ctucanfd_platform.o`.
- Driver help text points maintainers to upstream CTU CAN FD IP, Zynq, PCIe, and Intel SoC integration projects.

## Risks
- The base option is gated as `tristate ... if COMPILE_TEST`, so normal user visibility may be through selecting bus drivers.
- Platform support is OF-only in this file, which excludes non-OF platform registration.

## Test/build signals
- Expected build signals are object inclusion for selected symbols and dependency enforcement by Kconfig.
- Configuration testing should cover core-only compile test, PCI build with `PCI`, and platform build with `OF` plus `HAS_IOMEM`.
