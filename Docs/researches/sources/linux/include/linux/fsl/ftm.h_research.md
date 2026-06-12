# Research: sources/linux/include/linux/fsl/ftm.h

## Purpose
`ftm.h` defines register offsets and bit masks for Freescale/NXP FlexTimer Module hardware.

## Important APIs/Data Structures
The header provides offsets for status/control, counter, modulo, channel status/control and value registers, mode/sync/output/fault/filter/quadrature/PWM load registers. Bit definitions cover clock source and prescaler, overflow flags, center-aligned mode, mode control, quadrature decoder fields, fault status, channel edge/mode bits, `FTM_CSC()`/`FTM_CV()` channel offset macros, and `FTM_PS_MAX`.

## Control Flow
Drivers compute register addresses from the offsets, configure clock/prescaler and mode bits, program channel compare/capture registers, and monitor status/fault flags.

## Dependencies
It has no includes and relies on includers for integer/register access helpers.

## Integration Points
PWM, counter, or quadrature drivers for FTM hardware use these constants to program MMIO registers.

## Risks
Several values are raw register bit encodings; wrong shifts or channel numbers can program the wrong register. The quadrature filter erratum comment warns that some filter bits cannot be set on affected hardware.

## Test/Build Signals
Driver build, PWM period/duty tests, counter overflow, quadrature mode, channel offset calculations, and erratum-sensitive configurations provide signals.
