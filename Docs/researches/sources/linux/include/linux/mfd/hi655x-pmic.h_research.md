# Research: sources/linux/include/linux/mfd/hi655x-pmic.h

## Purpose
This header defines shared constants and core state for HiSilicon Hi655x PMIC support. It covers strided register addressing, IRQ status/mask layout, version range checks, and top-level PMIC interrupt bit names.

## Important APIs/Data Structures
`HI655X_BUS_ADDR(x)` and `HI655X_STRIDE` encode the 4-byte bus stride. IRQ layout constants define 32 IRQs in four 8-bit arrays, with status, mask, analog mask bases, mask value, and clear value. `struct hi655x_pmic` holds the device, regmap, GPIO descriptor, detected version, and regmap IRQ chip data.

## Control Flow
The parent PMIC driver reads the version register, validates the version range, sets up regmap IRQ handling over the four status/mask bytes, and exposes the regmap to child devices.

## Dependencies
The header includes GPIO consumer declarations and assumes device, regmap, and regmap-IRQ types are available through implementation includes.

## Integration Points
Regulator and power-management children share the regmap. IRQ mask constants integrate with regmap-irq and PMIC events such as power key transitions, VSYS thresholds, and over-temperature.

## Risks
The IRQ bit macros define bit positions and masks in the first status byte; array indexing must match the hardware layout. Strided bus addressing can cause silent misreads if logical and physical addresses are mixed.

## Test/Build Signals
Build signals are Hi655x PMIC users compiling with the struct and constants. Runtime signals include version detection, GPIO/IRQ setup, interrupt masking/clearing, and child regulator probes.
