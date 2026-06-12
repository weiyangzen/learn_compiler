# Research: sources/linux/drivers/mfd/sec-common.c

## Purpose
This file is the common Samsung S5M/S2M/S2MP PMIC MFD core used by both I2C and ACPM frontends. It selects child devices, parses common DT flags, initializes IRQ handling, applies common PMIC configuration, and provides suspend/resume and shutdown helpers.

## Important APIs/Data Structures
Exported APIs are `sec_pmic_probe()`, `sec_pmic_shutdown()`, and `sec_pmic_pm_ops`. Static MFD cell arrays describe children for S5M8767, S2DOS05, S2MPA01, S2MPG10, S2MPG11, S2MPS11/13/14/15, S2MPU02, and S2MPU05. `sec_pmic_parse_dt_pdata()` builds `struct sec_platform_data`.

## Control Flow
`sec_pmic_probe()` allocates `struct sec_pmic_dev`, stores parent state, parses DT booleans, initializes IRQs through `sec_irq_init()`, marks runtime PM active, selects the child cell array by `device_type`, adds MFD children with the IRQ domain from `sec_irq_init()`, applies S2MPS13 WRSTBI configuration if requested, and logs revision for non-S2MPG1x devices. Suspend optionally enables IRQ wake and disables the PMIC IRQ; resume reverses that. Shutdown clears PWRHOLD only for the supported manual-poweroff case.

## Dependencies
The file depends on MFD core, regmap, regmap-IRQ domains, Samsung core/IRQ/register headers, PM runtime, and the internal `sec-core.h` declarations. Bus-specific regmap creation is handled by `sec-i2c.c` or `sec-acpm.c`.

## Integration Points
Frontends call `sec_pmic_probe()` with the PMIC regmap, device type, IRQ, and optional I2C client. Child names and resources determine regulator, RTC, clock, GPIO, meter, and PMIC subdriver binding. DT booleans `samsung,s2mps11-acokb-ground` and `samsung,s2mps11-wrstbi-ground` influence shutdown/configuration behavior.

## Risks
`sec_irq_init()` returns `NULL` for S2DOS05 and for missing IRQs, but `sec_pmic_probe()` unconditionally calls `regmap_irq_get_domain(irq_data)`, so this path relies on either safe handling elsewhere or may be fragile. Manual poweroff currently supports only S2MPS11. Suspending disables the IRQ to protect RTC alarm handling, which can mask other PMIC events during suspend.

## Test/Build Signals
Build coverage should include both I2C and ACPM frontends plus Samsung child drivers. Runtime signals are correct child selection per device type, IRQ domain propagation, S2MPS13 WRSTBI update when configured, revision debug read, suspend/resume IRQ behavior, and shutdown PWRHOLD handling on supported boards.
