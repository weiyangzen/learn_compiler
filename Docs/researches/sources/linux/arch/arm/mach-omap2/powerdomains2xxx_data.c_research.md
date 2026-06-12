# Research: sources/linux/arch/arm/mach-omap2/powerdomains2xxx_data.c

## Purpose
Defines OMAP24xx and OMAP2430-specific powerdomain descriptors and registers them with the generic powerdomain framework during SoC init.

## Important APIs/Data Structures
- Powerdomain objects: `dsp_pwrdm`, `mpu_24xx_pwrdm`, `core_24xx_pwrdm`, and 2430-only `mdm_pwrdm`.
- Registration arrays: `powerdomains_omap24xx[]` and `powerdomains_omap2430[]`.
- Init entry points: `omap242x_powerdomains_init()` and `omap243x_powerdomains_init()`.

## Control Flow
- Each init function first checks the current CPU type.
- On match, it registers `omap2_pwrdm_operations`, registers the relevant domain arrays, and finishes with `pwrdm_complete_init()`.
- OMAP2430 layers its modem powerdomain array on top of the common 24xx array.

## Dependencies
- Depends on shared OMAP2/3 powerdomain descriptors, SoC-detection helpers, and the generic powerdomain framework.
- Uses OMAP24xx/2430 PRM offsets and bit definitions.

## Integration Points
- Runs during OMAP2 family PM setup to populate the runtime powerdomain registry.
- Supplies the domains consumed later by OMAP2 PM/clock code.

## Risks
- Registration order and CPU gating must remain correct or wrong domains could be exposed on the wrong silicon.
- Data tables encode memory-bank capabilities directly; mistakes would affect suspend/idle behavior.

## Test/Build Signals
- Build signal is successful compilation for OMAP24xx support.
- Runtime signals are successful powerdomain registration and stable PM behavior on OMAP2420/2430 systems.
