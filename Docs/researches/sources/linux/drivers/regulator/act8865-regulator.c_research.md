# Research: sources/linux/drivers/regulator/act8865-regulator.c

## Purpose

`act8865-regulator.c` supports Active-semi ACT8600, ACT8846, and ACT8865 PMIC regulators over I2C. It registers the variant-specific DCDC, LDO, switch, and fixed rails, handles ACT8865 suspend/mode behavior, optionally exposes system power-off, and includes a small ACT8600 charger power-supply status provider.

## Important APIs and Data Structures

- `struct act8865` stores the device regmap and optional power-off register/mask.
- Variant register definitions describe ACT8600, ACT8846, and ACT8865 register maps and enable/voltage fields.
- `act8600_regmap_config` restricts readable/writable/volatile ACT8600 registers; `act8865_regmap_config` is the simpler generic map used by ACT8846/ACT8865.
- `act8865_voltage_ranges[]` and `act8600_sudcdc_voltage_ranges[]` define selector-to-voltage mapping.
- `act8865_ops`, `act8865_ldo_ops`, and `act8865_fixed_ldo_ops` expose voltage, enable, mode, and suspend operations depending on rail capabilities.
- Regulator descriptor arrays `act8600_regulators[]`, `act8846_regulators[]`, `act8865_regulators[]`, and `act8865_alt_regulators[]` select the concrete rails for a detected PMIC.

## Control Flow

The I2C probe determines the PMIC type from DT compatible data or the I2C ID table, then selects descriptor arrays, regmap config, and optional power-off register values. For ACT8865, the `active-semi,vsel-high` DT property selects alternate DCDC voltage selector registers.

Probe allocates driver state, initializes the regmap, optionally installs `pm_power_off` when the device is a system power controller, and registers each regulator descriptor with the regulator core. Platform-data systems can provide per-regulator init data through `act8865_get_regulator_data()`. ACT8600 additionally registers a `power_supply` named `act8600-charger`, and ACT8865 unlocks expert registers by writing `ACT8865_SYS_UNLK_REGS`.

Mode control updates bit 5 in each regulator control register, with DCDC and LDO semantics inverted for standby/normal. Suspend enable/disable writes fixed values to rail-specific `*_SUS` registers. ACT8600 charger status reads `ACT8600_APCH_STAT` and maps two state bits to charging, not charging, discharging, or unknown.

## Dependencies

- I2C and regmap APIs.
- Device-tree compatibles `active-semi,act8600`, `active-semi,act8846`, and `active-semi,act8865`, or the matching I2C ID table.
- Optional platform data from `linux/regulator/act8865.h`.
- Regulator framework, power-supply framework for ACT8600 charger status, and global `pm_power_off` integration.
- DT regulator child nodes under the descriptors' `regulators` node and `of_match` names.

## Integration Points

- Registers as an I2C driver named `act8865`.
- Exposes regulator consumers for ACT88xx DCDC/LDO/switch rails.
- Can become the system power-off handler for ACT8846/ACT8865 when the DT node is marked as a system power controller.
- Exposes ACT8600 charger status as a power-supply device.

## Risks

- `pm_power_off` is global; only one provider can own it, and this driver only logs if another handler is already set.
- `act8865_power_off()` writes the PMIC shutdown register then spins forever, so incorrect power-off register data would hang shutdown.
- ACT8865 mode state is read from hardware but suspend state writes fixed magic values, making descriptor/register accuracy critical.
- The ACT8600 charger support reports only status and no health/current details.
- The output captured from the source shows table-heavy code where descriptor order must match enum IDs and DT bindings.

## Test and Build Signals

- Built by the regulator configuration that includes the `act8865` I2C driver and optional power-supply support.
- Compile coverage should include OF and non-OF ID-table probing.
- Runtime tests should cover all three PMIC variants, `active-semi,vsel-high`, regulator enable/voltage/mode/suspend operations, ACT8600 charger status values, and system-power-controller shutdown behavior.
