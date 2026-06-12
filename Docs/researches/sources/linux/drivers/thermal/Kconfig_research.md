# Research: sources/linux/drivers/thermal/Kconfig

## Purpose

This Kconfig file defines the generic Linux thermal subsystem configuration, default governor choice, cooling-device options, thermal framework features, and a broad set of platform thermal driver symbols and submenu inclusions.

## Important APIs/data structures

- `menuconfig THERMAL` gates the thermal subsystem.
- Feature symbols include `THERMAL_NETLINK`, `THERMAL_STATISTICS`, `THERMAL_DEBUGFS`, `THERMAL_CORE_TESTING`, `THERMAL_HWMON`, `THERMAL_OF`, and `THERMAL_EMULATION`.
- The default-governor choice selects one of the thermal governors and selects/depends on corresponding `THERMAL_GOV_*` symbols.
- Cooling symbols include `CPU_THERMAL`, `CPU_FREQ_THERMAL`, `CPU_IDLE_THERMAL`, `DEVFREQ_THERMAL`, and `PCIE_THERMAL`.
- Platform symbols include `AIROHA_THERMAL`, `AMLOGIC_THERMAL`, and many other SoC/PMIC thermal drivers.

## Control flow

When `THERMAL` is enabled, Kconfig exposes framework features, governor selection, cooling-device support, and platform drivers subject to architecture, OF, I/O memory, and subsystem dependencies. Nested `source` statements include vendor-specific Kconfig files for Mediatek, Intel, Broadcom, TI, Samsung, ST, Renesas, Tegra, and Qualcomm thermal drivers.

## Dependencies

Dependencies span networking, debugfs, hwmon, OF, energy model, CPU frequency, idle injection, devfreq/OPP, PCIe port bus, architecture symbols, MFD/syscon, IIO, and compile-test options. Individual platform drivers express their hardware and framework dependencies here.

## Integration points

`drivers/thermal/Makefile` consumes these symbols to build the thermal core, governors, cooling devices, and platform drivers. Device-tree thermal-zone registration in platform drivers depends on `THERMAL_OF`. `THERMAL_HWMON` enables hwmon exposure for registered sensors.

## Risks

Kconfig dependencies determine which drivers can be compiled in cross-architecture builds. Missing `COMPILE_TEST` or framework dependencies can hide build failures; overly broad dependencies can enable drivers without required APIs. Default governor selection affects system behavior, so new governors or changes to defaults should be reviewed carefully. Some source statements are inside architecture-gated menus and may limit visibility unexpectedly.

## Test/build signals

Configuration tests should enable `THERMAL=y/m` with each governor, with and without `THERMAL_OF`, `THERMAL_HWMON`, netlink, debugfs, and testing support. Platform build tests should include `AIROHA_THERMAL` and `AMLOGIC_THERMAL` with their dependencies and compile-test where allowed. Menu tests should confirm vendor submenu visibility under the documented architecture conditions.
