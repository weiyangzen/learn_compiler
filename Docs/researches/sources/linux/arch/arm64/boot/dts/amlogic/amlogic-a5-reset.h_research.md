# Research: sources/linux/arch/arm64/boot/dts/amlogic/amlogic-a5-reset.h

## Purpose
This header provides the reset-ID namespace for Amlogic A5 device trees. It plays the same role as the A4 header but reflects the A5-specific reset topology, including DSPA, NNA, and slightly different always-on bridge wiring.

## Important APIs/Data Structures
The file exports `RESET_*` macros partitioned by reset bank comments. Important IDs cover USB, audio, DDR, DSPA, NNA, Ethernet, SPI, RSA, watchdog, RTC, PWM, UART, I2C, SD/eMMC, and NIC bridge resets. The macros are the only API surface and are intended for use in reset phandles within DTS content.

## Control Flow
As a binding header, it has no executable control flow. Its values are compiled into DTBs when DTS sources reference the symbolic names, after which runtime reset behavior is driven entirely by the reset controller subsystem and the hardware register map those IDs target.

## Dependencies
It depends on consistent numbering with the A5 reset controller driver and hardware documentation. DTS files, overlays, or SoC include files that describe A5 peripherals are the primary consumers.

## Integration Points
The header integrates with the DTS preprocessor path and with the generic reset-controller binding style used throughout arm64 vendor trees. Compared with A4, it also captures SoC evolution by adding or renaming reset lines for A5-only blocks.

## Risks
The main risk is silent semantic drift between SoC revisions. Since A4 and A5 look structurally similar, copying definitions between them without rechecking numeric layout would produce hard-to-debug peripheral failures. There is also a misleading bank comment (`104-105`) near the UART region that reinforces the need to trust the numeric macros rather than the prose alone.

## Test/Build Signals
Successful DT preprocessing only proves the names exist. Better signals are board-level probe success for A5 peripherals that depend on DSP, NNA, storage, or UART resets and any schema or boot tests that compare generated reset IDs against expected controller bindings.
