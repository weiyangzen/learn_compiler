# Research: sources/linux/arch/arm/mach-omap2/powerdomains33xx_data.c

## Purpose
Defines AM33xx powerdomain descriptors, including explicit control/status offsets and memory-bank masks used by the AM33xx powerdomain backend.

## Important APIs/Data Structures
- Powerdomain objects: `gfx_33xx_pwrdm`, `rtc_33xx_pwrdm`, `wkup_33xx_pwrdm`, `per_33xx_pwrdm`, `mpu_33xx_pwrdm`, and `cefuse_33xx_pwrdm`.
- Registration array: `powerdomains_am33xx[]`.
- Init hook: `am33xx_powerdomains_init()`.

## Control Flow
- `am33xx_powerdomains_init()` registers `am33xx_pwrdm_operations`, registers all AM33xx domain descriptors, and completes initialization.
- Most of the file is structured data describing supported power states and per-bank masks for the AM33xx PRM layout.

## Dependencies
- Depends on `powerdomain.h`, PRCM common headers, and AM33xx PRM register definitions.

## Integration Points
- Supplies the runtime registry used by `pm33xx-core.c` and the generic powerdomain framework.
- The explicit mask fields are consumed by the AM33xx `pwrdm_ops` backend rather than the OMAP2/3/4-style generic mask helpers.

## Risks
- AM33xx domains have many explicit mask fields; inconsistencies between mask fields and supported-state bitmaps would be difficult to diagnose.
- The `cefuse` domain is intentionally turned off on GP devices later in PM init, so incorrect domain semantics can affect boot-time assumptions.

## Test/Build Signals
- Build signal is successful AM33xx PM compilation.
- Runtime signals are valid domain registration and correct suspend/off-state handling on AM335x-class devices.
