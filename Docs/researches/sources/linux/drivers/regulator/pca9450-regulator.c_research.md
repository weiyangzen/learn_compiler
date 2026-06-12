# Research: sources/linux/drivers/regulator/pca9450-regulator.c

## Purpose

This I2C driver supports NXP PCA9450-family PMIC regulators, including PCA9450A, PCA9450B/C, PCA9451A, and PCA9452. It registers chip-specific buck and LDO descriptors, configures dynamic voltage scaling levels, handles PMIC interrupts, programs reset/power timing from DT, and installs a restart handler.

## Important APIs and Data Structures

- `struct pca9450` stores device state, regmap, optional SD_VSEL GPIO, chip type, regulator count, IRQ, and LDO5 SD_VSEL policy.
- `struct pca9450_regulator_desc` embeds `struct regulator_desc` and DVS register metadata in `struct pc9450_dvs_config`.
- Regulator arrays `pca9450a_regulators`, `pca9450bc_regulators`, and `pca9451a_regulators` define chip-specific rails and descriptors.
- Operation sets include DVS buck, normal buck, LDO, and special LDO5 callbacks.
- `pca9450_set_dvs_levels()` parses `nxp,dvs-run-voltage` and `nxp,dvs-standby-voltage` per buck and writes matching selector values.

## Control Flow

Probe selects the descriptor table from OF match data, initializes an I2C regmap, reads and validates the PMIC device ID against the requested compatible, registers each regulator descriptor, and remembers the LDO5 rdev. If an IRQ is present, it requests a threaded handler and unmasks selected fault interrupts. It clears `BUCK123_PRESET_EN`, parses PMIC-level OF reset and timing properties, obtains the optional LDO5 `sd-vsel` GPIO, records whether LDO5 is fixed low, and registers a system restart handler. Buck mode callbacks set or read force-PWM bits from the DVS config. LDO5 voltage callbacks choose between the normal LDO5 control register and the low-side register based on fixed-low policy or GPIO state.

## Dependencies

The driver depends on I2C, regmap, GPIO consumer APIs, interrupt support, restart/sys-off APIs, NXP PCA9450 register definitions, DT binding mode constants, and regulator OF parsing. It binds through OF compatibles such as `nxp,pca9450a`, `nxp,pca9450b`, `nxp,pca9450c`, `nxp,pca9451a`, and `nxp,pca9452`.

## Integration Points

Regulator child nodes are under `regulators` and use uppercase match strings like `BUCK1` in descriptors. PMIC-level DT properties configure watchdog reset behavior, PMIC reset debounce, on/off debounce, power sequencing steps, restart delay, and optional I2C level translator mode. The LDO5 regulator node can provide `sd-vsel` GPIO and `nxp,sd-vsel-fixed-low`.

## Risks

Probe stores `ldo5` while iterating descriptors and later uses it unconditionally for GPIO lookup; descriptor tables must always include LDO5 on supported types. PCA9451A skips LDO3 by name, so descriptor name changes can alter registration. DVS voltage properties must exactly match one listed voltage; unsupported values return the last regulator-list result rather than a custom diagnostic. The code reads `npx,pmic-rst-b-debounce-ms`, which appears inconsistent with the surrounding `nxp,*` property namespace and should be checked against bindings.

## Test and Build Signals

Build should cover I2C, regmap, GPIO, sys-off, and PCA9450 headers. Probe testing should validate all compatible strings, device-ID mismatch rejection, IRQ request/unmasking, DVS property parsing, reset/timing property validation, and restart-handler registration. Runtime tests should cover buck mode switching, ramp delay on DVS bucks, LDO5 voltage register selection with GPIO/fixed-low cases, interrupt logging, and system restart command behavior.
