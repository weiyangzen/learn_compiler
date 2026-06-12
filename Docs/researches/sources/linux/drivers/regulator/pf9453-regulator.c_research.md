# Research: sources/linux/drivers/regulator/pf9453-regulator.c

## Purpose
This I2C driver supports the NXP PF9453 PMIC regulator block. It exposes four bucks, two LDOs, and LDOSNVS, handles protected register writes through an unlock/lock sequence, configures optional DVS levels for BUCK2, and logs PMIC interrupt events.

## Important APIs/Data Structures
`struct pf9453` stores device, regmap, optional `sd-vsel` GPIO, and IRQ. `struct pf9453_regulator_desc` wraps a regulator descriptor plus DVS register metadata. `pf9453_regulators[]` defines all regulator descriptors and terminates with an empty entry. `pf9453_pmic_write()` centralizes writes, including read-modify-write and protected-register unlock. Custom regulator ops replace generic regmap writes so protected voltage/enable/ramp fields can be updated correctly.

## Control Flow
`pf9453_i2c_probe()` requires an IRQ, initializes regmap, verifies the device ID high nibble, registers all descriptors from match data, requests the threaded IRQ, unmasks selected interrupts, configures WDOG_B warm or cold reset behavior from device tree, and drives optional `sd-vsel` high so LDO1 uses the expected voltage register. BUCK2 OF parsing calls `pf9453_set_dvs_levels()` to program run and standby DVS voltages. The IRQ handler reads INT1 and logs named interrupt causes.

## Dependencies
The driver depends on I2C, GPIO descriptors, interrupts, regmap, OF matching, regulator core, and regulator OF parsing. It relies on register-level PF9453 knowledge for protected voltage registers, reset behavior, interrupt masks, and `sd-vsel` selection.

## Integration Points
The compatible string is `nxp,pf9453`. Regulator child nodes are under `regulators` and use uppercase OF match strings such as `BUCK1`, `BUCK2`, `LDO1`, and `LDO-SNVS`. Optional properties include `nxp,dvs-run-voltage`, `nxp,dvs-standby-voltage`, `nxp,wdog_b-warm-reset`, and an `sd-vsel` GPIO.

## Risks
The BUCK2 descriptor repeats `.run_mask`, and protected write paths bypass some generic regmap helper semantics. The interrupt handler logs faults but does not call regulator notifier chains, so consumers may not receive regulator events. `buck_set_dvs()` only accepts exact voltage matches and returns the last list-voltage result if no match is found. The driver requires an IRQ and will fail probe without one.

## Test/Build Signals
Build with I2C, GPIO, IRQ, OF, REGMAP, and REGULATOR. Runtime validation should cover protected voltage writes, BUCK2 ramp delay selection, exact DVS property programming, WDOG_B reset configuration, SD_VSEL GPIO acquisition, all seven regulator registrations, and interrupt logging after INT1 events.
