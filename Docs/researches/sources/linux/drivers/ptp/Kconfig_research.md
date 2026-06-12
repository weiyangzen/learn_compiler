# Research: sources/linux/drivers/ptp/Kconfig

## Purpose
`drivers/ptp/Kconfig` defines the Linux PTP Hardware Clock configuration menu. It enables the core PTP character-device framework and selects individual hardware/virtual clock drivers with their platform, bus, and framework dependencies.

## Important APIs/Data Structures
- `PTP_1588_CLOCK` is the core tristate for the PTP class/character device framework and selects PPS plus network PTP packet classification.
- `PTP_1588_CLOCK_OPTIONAL` lets other drivers depend on optional PTP support without forcing a built-in/module mismatch.
- Driver symbols in this subset include `PTP_1588_CLOCK_DTE`, `PTP_1588_CLOCK_IDT82P33`, `PTP_1588_CLOCK_IDTCM`, `PTP_1588_CLOCK_FC3W`, and `PTP_DFL_TOD`.

## Control Flow
Kconfig presents a `PTP clock support` menu. Selecting the core symbol permits PTP clocks as character devices; selecting individual driver symbols controls which objects the Makefile builds. Dependencies prevent drivers from being enabled without their transport/framework requirements, such as I2C for Renesas/IDT timing chips, FPGA_DFL for DFL ToD, HAS_IOMEM for MMIO devices, and architecture guards for platform-specific clocks.

## Dependencies
The core depends on `NET` and `POSIX_TIMERS`; individual drivers depend on PTP core plus bus/framework symbols such as `I2C`, `FPGA_DFL`, `HAS_IOMEM`, `PCI`, `ACPI`, `COMMON_CLK`, or architecture-specific options.

## Integration Points
The symbols defined here are consumed by `drivers/ptp/Makefile` and by other network/platform drivers that depend on `PTP_1588_CLOCK_OPTIONAL` or `PTP_1588_CLOCK` to expose hardware timestamping clocks.

## Risks
Wrong dependency choices can create link errors when a built-in driver references modular PTP core helpers. Defaults such as `default y` on platform-specific clocks can surprise defconfigs. Optional support must be used carefully so dummy helpers are available when PTP is disabled.

## Test/Build Signals
Signals include `olddefconfig` visibility of expected symbols, correct object inclusion in `drivers/ptp/Makefile`, and successful builds for combinations where PTP is disabled, modular, and built-in.
