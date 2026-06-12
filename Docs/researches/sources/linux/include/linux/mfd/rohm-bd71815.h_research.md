# Research: sources/linux/include/linux/mfd/rohm-bd71815.h

## Purpose
`rohm-bd71815.h` is the shared register, regulator, interrupt, charger, RTC, GPIO, LED, and coulomb-counter definition header for the ROHM BD71815 PMIC. It provides constants used by the MFD core and child drivers to address hardware blocks and to map the PMIC's interrupt/status layout into Linux subsystems.

## Important APIs/Data Structures
The first enum assigns regulator IDs for five bucks, multiple LDOs, DDR reference, low-power-state retention LDO, WLED, and the regulator count. The large register enum starts at `BD71815_REG_DEVICE` and covers power control, buck/LDO mode and voltage registers, LED controls, GPO/OUT32K, RTC and alarm registers, configuration/status registers, charger and battery registers, coulomb-counter and measurement registers, interrupt status/mask registers, GPIO, and final register bounds.

Macros define regulator enable state, buck ramp rates and mode bits, buck DVS defaults, LED dimming and mode bits, LDO enable and mode bits, 32 kHz output mode, battery/DCIN status bits, RTC alarm bits, power-on interrupt bits, restart/ready/GPIO drive bits, interrupt mask values, individual interrupt bit masks, coulomb-counter control flags, current-direction bits, and charger/LED settings.

Interrupt enums define grouped mask defaults and individual IRQ IDs spanning BUCK, DCIN, VSYS, charger, battery, battery monitor, coulomb counter, temperature, and RTC alarm sources.

## Control Flow
The MFD core uses the register map and interrupt definitions to initialize regmap and regmap IRQ handling. Regulator child code uses regulator IDs, voltage registers, mode registers, ramp masks, and state bits to register rails and control modes. Charger/power-supply code reads DCIN, charger, battery, temperature, measurement, and coulomb-counter registers. RTC code uses the RTC start/alarm constants and alarm interrupt IDs. GPIO/clock/LED users use the GPO, OUT32K, and LED bit definitions.

## Dependencies
The header includes `<linux/regmap.h>` and relies on kernel `BIT()` style helpers. It exposes no concrete parent structure, so implementation code must carry shared state separately, typically through ROHM MFD/regmap helpers.

## Integration Points
Regulator integration depends on the regulator ID order and the matching buck/LDO voltage and mode constants. Regmap IRQ integration depends on the interrupt status/mask register layout, group masks, individual IRQ enum order, and per-bit mask macros. Power-supply integration depends on charger, battery, temperature, voltage/current measurement, and coulomb-counter constants. RTC integration uses `BD71815_REG_RTC_START`, `BD71815_REG_RTC_ALM_START`, alarm masks, and RTC IRQ IDs.

## Risks
The register enum is long and positional, with explicit jumps for some register ranges. Adding or moving entries can accidentally change numeric register addresses. Several status macros are repeated or similarly named, so users must apply them to the correct status register. Charger, coulomb-counter, and battery monitor registers contain multi-byte values and direction bits; callers must preserve sign/direction semantics and read related registers consistently.

Regulator and IRQ enum order is a cross-file contract with descriptor arrays and regmap IRQ tables. LED, GPIO, restart, and 32 kHz output bits affect board-visible behavior, so writes must be masked carefully.

## Test/Build Signals
Build signals include successful compilation of BD71815 MFD, regulator, RTC, power-supply, GPIO, clock, LED, and IRQ users. Runtime signals include correct register map bounds, expected regulator registration count, charger and battery status changes matching hardware, coulomb-counter enable/reset behavior, RTC alarm interrupts, LED control, GPIO output-drive configuration, and no spurious IRQs after mask/status setup.
