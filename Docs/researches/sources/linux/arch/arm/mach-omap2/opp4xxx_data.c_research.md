# Research: sources/linux/arch/arm/mach-omap2/opp4xxx_data.c

## Purpose
Defines OMAP4-family voltage-domain calibration tables for OMAP443x and OMAP446x MPU, IVA, and CORE rails.

## Important APIs/Data Structures
- Exported arrays: `omap443x_vdd_mpu_volt_data[]`, `omap443x_vdd_iva_volt_data[]`, `omap443x_vdd_core_volt_data[]`, `omap446x_vdd_mpu_volt_data[]`, `omap446x_vdd_iva_volt_data[]`, and `omap446x_vdd_core_volt_data[]`.
- Entries use `VOLT_DATA_DEFINE()` with nominal voltage, efuse location, and VP/SmartReflex tuning fields.

## Control Flow
- Pure data declarations with zeroed sentinel termination.
- Runtime PM code chooses the correct array based on SoC revision and target voltage domain.

## Dependencies
- Depends on OMAP4 fuse constants from `control.h` and the shared OPP/voltage helpers in `omap_opp_data.h`.

## Integration Points
- Feeds the OMAP voltage framework for OMAP4-family PMIC and DVFS setup.
- Complements `omap_twl.c` and `pmic-cpcap.c`, which define PMIC-side behavior for the same domains.

## Risks
- OMAP443x and OMAP446x differ in supported voltages, so cross-wiring the tables would be dangerous.
- The table includes high-performance points like turbo/nitro variants; mistakes are likely to show up as load instability rather than compile failures.

## Test/Build Signals
- Build signal is successful compilation into OMAP4 PM support.
- Runtime signal is correct voltage scaling and stable operation at each OPP on supported silicon revisions.
