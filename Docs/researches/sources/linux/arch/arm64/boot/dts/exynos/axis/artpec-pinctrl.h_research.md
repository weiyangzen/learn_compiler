# Research: sources/linux/arch/arm64/boot/dts/exynos/axis/artpec-pinctrl.h

## Purpose
This header defines ARTPEC-specific pinctrl constants for Axis device trees. It gives symbolic values for pull configuration, mux function selection, and drive-strength settings used by ARTPEC pinctrl nodes.

## Important APIs/Data Structures
The API consists of `ARTPEC_PIN_PULL_*`, `ARTPEC_PIN_FUNC_*`, and `ARTPEC_PIN_DRV_*` macros. Together they encode the values expected by pin configuration properties in DTS. The drive-strength constants are explicitly documented as ARTPEC-specific, which distinguishes them from the broader Samsung Exynos constants used elsewhere.

## Control Flow
There is no runtime control flow. DTS files include the header, use the macros in pin configuration properties, and the compiled constants are later consumed by the ARTPEC pinctrl driver during hardware initialization.

## Dependencies
The header depends on the Axis ARTPEC pinctrl binding schema and on DTS files selecting the correct constant family for the underlying SoC. It also sits adjacent to the local Axis Makefile because the corresponding boards will likely include it.

## Integration Points
Integration occurs in ARTPEC board and SoC DTS fragments that describe pin groups for GPIO, alternate-function, and interrupt modes. The values are part of the contract between device-tree authoring and the hardware-specific pinctrl driver.

## Risks
Pinctrl constants are low-level and type-poor; using an ARTPEC value in the wrong property or copying Exynos-style assumptions into ARTPEC DTS content can produce subtle electrical or muxing issues that compile cleanly but fail on hardware.

## Test/Build Signals
Build signals are successful preprocessing and dtc parsing for ARTPEC DTS files. Runtime confidence comes from ARTPEC peripherals appearing on the intended pins and from pinctrl debug output matching the configured pull and drive-strength values.
