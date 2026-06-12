# Research: sources/linux/arch/arm/mach-pxa/spitz_pm.c

## Purpose
Implements the Spitz/Borzoi/Akita board-specific charger backend that plugs Sharp handheld hardware details into the generic `sharpsl_pm` core.

## Important APIs/Data Structures
- Board hooks include `spitz_charger_init()`, `spitz_measure_temp()`, `spitz_charge()`, `spitz_discharge()`, `spitz_discharge1()`, `spitz_presuspend()`, `spitz_postsuspend()`, `spitz_should_wakeup()`, `spitz_charger_wakeup()`, and `spitzpm_read_devdata()`.
- The static `struct sharpsl_charger_machinfo` instance supplies all thresholds, GPIO IDs, and callbacks consumed by `sharpsl_pm.c`.
- `spitzpm_init()` creates the `sharpsl-pm` platform device on supported machines.

## Control Flow
Initialization is machine-gated and allocates/registers the platform device only on Spitz-family boards. After probe, the generic Sharp PM driver repeatedly calls back into this file to sample ADC/GPIO data, control charger transistors, and decide wake behavior. During suspend the board code may repurpose GPIO muxing and restore it after resume.

## Dependencies
Depends on SharpSL PM interfaces, Spitz GPIO definitions, PXA GPIO/pinmux support, and machine-type checks. Device-data sampling combines raw GPIO reads with the MAX1111 ADC helper exported by `sharpsl_pm.c`.

## Integration Points
This is the glue layer between `spitz.c` hardware descriptions and `sharpsl_pm.c` policy logic. It also influences system suspend by providing `should_wakeup`, `presuspend`, and `postsuspend` hooks.

## Risks
The code encodes charger thresholds and several board-specific side effects in callbacks. Small mistakes in pinmux handling or GPIO polarity can produce charging failures that are hard to diagnose from the generic PM side.

## Test/Build Signals
Registered through `module_init(spitzpm_init)` but effectively used as board support. Good signals are successful `sharpsl-pm` platform-device creation, valid battery sampling, and suspend/resume with charger wake behavior intact.
