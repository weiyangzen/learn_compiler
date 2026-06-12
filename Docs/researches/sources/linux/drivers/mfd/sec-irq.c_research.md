# Research: sources/linux/drivers/mfd/sec-irq.c

## Purpose
This file defines Samsung PMIC regmap IRQ chips and the helper that installs the correct IRQ controller for each supported S5M/S2M/S2MP device type. It also handles the special chained common-to-PMIC interrupt topology of S2MPG10 and S2MPG11.

## Important APIs/Data Structures
The exported function is `sec_irq_init(struct sec_pmic_dev *sec_pmic)`. Static `regmap_irq` arrays enumerate interrupt bits for S2MPG10/11 common and PMIC spaces, S2MPS11, S2MPS14-like devices, S2MPU02, S2MPU05, and S5M8767. Static `regmap_irq_chip` objects define status, mask, acknowledge, register count, and optional domain suffix.

## Control Flow
`sec_irq_init()` switches on `sec_pmic->device_type`. Most devices add one regmap IRQ chip directly on `sec_pmic->regmap_pmic` and the parent IRQ. S2DOS05 returns `NULL`. S2MPG10/11 call `sec_irq_init_s2mpg1x()`, which gets the attached `common` regmap, adds a common IRQ chip on the physical IRQ, maps the PMIC parent virtual IRQ, and adds a chained PMIC IRQ chip on `regmap_pmic`.

## Dependencies
The file depends on regmap-IRQ, Samsung core and per-chip IRQ/register headers, and `sec-core.h`. S2MPG1x requires that `sec-acpm.c` attached a named `common` regmap before common probe calls `sec_irq_init()`.

## Integration Points
`sec-common.c` consumes the returned `regmap_irq_chip_data` to pass an IRQ domain into MFD child registration. Child resources such as RTC alarm IRQs are defined in common cell arrays and resolved through these IRQ domains.

## Risks
The S2MPG1x chained path depends on parent virtual IRQ mapping and a named common regmap; missing either aborts probe. `S2MPS1X_IRQ_CHIP_COMMON_DATA` reuses the S2MPS14 IRQ array for S2MPS13 and S2MPS15, which assumes compatible masks/registers. Returning `NULL` for S2DOS05 or no physical IRQ requires callers to avoid dereferencing an absent IRQ domain.

## Test/Build Signals
Build coverage includes all Samsung PMIC variants selected in Kconfig. Runtime signals include successful direct regmap IRQ registration for classic I2C PMICs, chained IRQ registration for S2MPG10/11 ACPM devices, and correct RTC/regulator child IRQ delivery.
