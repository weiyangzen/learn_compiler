# Research: sources/linux/include/linux/mfd/mt6331/registers.h

## Purpose
This header provides the MT6331 PMIC register map. It names offsets for startup, identity, top-level status/control, clocks, resets, interrupts, regulator controls, RTC, audio, AUXADC, and accessory detection.

## Important APIs/Data Structures
The file is macro-only. Important families include `MT6331_STRUP_CON*`, `MT6331_HWCID`/`SWCID`, `MT6331_TOP_*`, top clock/reset set/clear registers, `MT6331_INT_CON*` and related interrupt registers, regulator and over-current status/control registers, RTC offsets, audio top registers, `MT6331_AUXADC_ADC*`, `MT6331_AUXADC_RQST*`, `MT6331_AUXADC_CON*`, and `MT6331_ACCDET_CON*`.

## Control Flow
Runtime flow is regmap-based: the MFD core and child drivers use these offsets to detect chip ID, configure top clocks/resets, enable interrupts, control regulators, read RTC state, request/read AUXADC channels, and configure accessory detection.

## Dependencies
The header has no includes. It depends on the MT6331 PMIC regmap implementation and aligns with IRQ metadata from `mt6331/core.h`.

## Integration Points
It integrates with MT6331 MFD core, IRQ controller, regulator, RTC, AUXADC, audio, and accessory-detection drivers. The interrupt-control addresses must match the grouped IRQ-number macros in the core header.

## Risks
Raw address constants are hardware ABI. The map contains many adjacent 16-bit-spaced offsets, increasing risk of accidental misaddressing. Any mismatch between `MT6331_INT_*` registers and the core IRQ group macros can break IRQ masking or status handling.

## Test/Build Signals
Build signals include successful compilation of MT6331 drivers using these macros. Runtime signals include readable HWCID/SWCID, working top-level set/clear operations, correct IRQ status/mask behavior, regulator writes, RTC access, AUXADC reads, and accessory-detection events.
