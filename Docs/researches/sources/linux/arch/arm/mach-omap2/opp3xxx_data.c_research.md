# Research: sources/linux/arch/arm/mach-omap2/opp3xxx_data.c

## Purpose
Defines OMAP3-family voltage-domain calibration tables for MPU and CORE rails on OMAP34xx and OMAP36xx, using the newer `omap_volt_data` representation rather than the old OMAP2 PRCM table format.

## Important APIs/Data Structures
- Exported arrays: `omap34xx_vddmpu_volt_data[]`, `omap34xx_vddcore_volt_data[]`, `omap36xx_vddmpu_volt_data[]`, and `omap36xx_vddcore_volt_data[]`.
- Each entry is built with `VOLT_DATA_DEFINE()` and records nominal voltage, efuse offset, and SmartReflex error-gain metadata.

## Control Flow
- No executable logic; arrays terminate with a zeroed sentinel entry.
- PM/voltage code later selects the correct array based on SoC family and voltage domain.

## Dependencies
- Uses fuse-offset constants from `control.h`, helper macros from `omap_opp_data.h`, and PM integration headers.

## Integration Points
- Consumed by OMAP3 voltage and SmartReflex code after PM late init.
- Works together with `omap_twl.c`, which provides PMIC-side conversion behavior for the same domains.

## Risks
- Wrong nominal voltages or fuse-offset metadata can produce unstable DVFS or miscalibrated SmartReflex behavior.
- Data-only structure means most errors compile cleanly and appear only under load or suspend transitions.

## Test/Build Signals
- Build signal is successful compilation and symbol export for OMAP3 PM consumers.
- Runtime signal is stable OPP selection and voltage scaling on OMAP34xx/36xx devices.
