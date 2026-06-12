# Research: sources/linux/drivers/ptp/ptp_clockmatrix.h

## Purpose
`ptp_clockmatrix.h` defines private constants, firmware-version helpers, enums, and state structures for the Renesas/IDT ClockMatrix PTP hardware clock driver.

## Important APIs/Data Structures
- Firmware and topology constants include `FW_FILENAME`, `MAX_TOD`, `MAX_PLL`, `MAX_REF_CLK`, TOD mask/output-mask addresses, default TOD-to-PLL mappings, phase pull-in thresholds, and transfer limits.
- `IDTCM_FW_REG(FW, VER, REG)` selects register names based on detected firmware version.
- `enum fw_version` and `enum ptp_pll_mode` describe firmware compatibility and PTP PLL operating modes.
- `struct idtcm_channel` embeds `ptp_clock_info`, the registered `ptp_clock`, TOD/DPLL register offsets, mode hooks, current frequency, EXTTS state, PLL/TOD/output IDs, and phase-pull-in controls.
- `struct idtcm` stores all channels, device/regmap/MFD pointers, firmware version string, masks, delayed EXTTS polling work, global lock, and write-overhead calibration state.
- `struct idtcm_fwrc` describes packed firmware records.

## Control Flow
The header itself has no executable flow. `ptp_clockmatrix.c` fills `idtcm` from platform/MFD/regmap state, configures each `idtcm_channel`, loads optional firmware records, and registers one PHC per enabled TOD channel.

## Dependencies
It depends on Linux ktime, PTP clock, regmap, and MFD register definitions from `linux/mfd/idt8a340_reg.h`.

## Integration Points
The C driver includes this header for all private state and constants. Kconfig/Makefile build it as part of `ptp_clockmatrix.o`; no external module should rely on these private definitions.

## Risks
Firmware-version-dependent register selection is centralized here; incorrect version detection can write wrong addresses. Capacity constants bound array sizes and must match hardware capabilities. The shared lock pointer in `struct idtcm` must be initialized before channel operations use it.

## Test/Build Signals
Build signals include successful compilation against current MFD register headers. Runtime signals include correct firmware version string parsing, mask/register writes matching hardware generation, and one registered PHC per configured TOD.
