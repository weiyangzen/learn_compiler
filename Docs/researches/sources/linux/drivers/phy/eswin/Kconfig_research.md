# Research: sources/linux/drivers/phy/eswin/Kconfig

## Purpose

This Kconfig file defines the ESWIN EIC7700 SATA SerDes/PHY driver option. It makes the SATA PHY driver available for ESWIN platforms and compile-test builds.

## Important APIs and Data Structures

- `config PHY_EIC7700_SATA` is a tristate symbol.
- It depends on `ARCH_ESWIN || COMPILE_TEST`.
- It depends on `HAS_IOMEM` because the driver maps MMIO registers.
- It selects `GENERIC_PHY` for PHY provider support.

## Control Flow

When dependencies are satisfied, Kconfig exposes `eic7700 Sata SerDes/PHY driver`. Selection of this symbol drives kbuild through the ESWIN Makefile, which adds `phy-eic7700-sata.o`.

## Dependencies

The option is platform-gated to ESWIN or compile-test builds and requires MMIO capability. Generic PHY is selected automatically.

## Integration Points

The Makefile consumes `CONFIG_PHY_EIC7700_SATA`. The help text documents SATA 1.5, 3.0, and 6.0 Gb/s support for one host port.

## Risks

If `HAS_IOMEM` is missing, the option is unavailable even under ESWIN platform builds. If the symbol name diverges from the Makefile rule, the SATA PHY source will not build.

## Test and Build Signals

Build with `CONFIG_PHY_EIC7700_SATA=m` should produce the `phy-eic7700-sata` module. Build with `CONFIG_PHY_EIC7700_SATA=y` should compile the object into the kernel PHY subsystem.
