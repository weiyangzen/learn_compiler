# Research: sources/linux/include/linux/mfd/wcd934x/registers.h

## Purpose
This header is the large register and bitfield map for the Qualcomm WCD934x audio codec, including codec, analog, interrupt, Slimbus, SoundWire/AHB bridge, clock, MBHC, TX/RX path, compander, boost, sidetone, CPR, TLMM, and selector-window definitions.

## Important APIs/data structures
The file defines only macros. Major groups include RPM clock/reset, chip ID and efuse, interrupt status/mask/clear registers, 32 IRQ numbers, analog bias/micbias/headphone/MBHC/class-H controls, clock and SIDO controls, codec TX/RX path instance macros, compander and boost masks, input muxes, sidetone IIR registers, CPR/TLMM registers, `WCD934X_MAX_REGISTER`, selector-window constants, and Slimbus port macros plus manufacturer/product IDs.

## Control flow
There is no executable code. Runtime control flow is table-driven register programming: clients select an audio path or interrupt source, compute instance addresses where needed, then apply masks through regmap/Slimbus-aware access.

## Dependencies
It relies on `BIT()` and `GENMASK()` from kernel bitops but does not include them directly. It is paired with the WCD934x core state header.

## Integration points
Codec, MBHC, Slimbus, interrupt, clock, regulator/power, and audio routing code share these constants.

## Risks
The register space spans normal, windowed, Slimbus slave, CPR, and TLMM ranges; using the wrong access path can target the wrong hardware. A few duplicate macro names/definitions exist, so edits should preserve compatibility.

## Test/build signals
Build signals include macro availability in codec and MFD users. Runtime signals include correct IRQ numbering, chip ID reads, Slimbus port configuration, TX/RX path routing, MBHC button detection, and non-windowed/windowed register access.
