# Research: sources/linux/drivers/regulator/da9055-regulator.c

## Purpose

`da9055-regulator.c` implements regulator support for the Dialog DA9055 PMIC. It registers two buck regulators and six LDOs, supports normal/suspend voltage register sets A/B, mode control, buck current limits, optional GPIO-controlled enable/register-set selection, suspend voltage/state operations, and LDO5/LDO6 over-current notifications.

## Important APIs and Data Structures

- Register-layout structures:
  - `struct da9055_conf_reg` stores control register, register-set select mask, and enable mask.
  - `struct da9055_volt_reg` stores voltage register set A, voltage register set B, sleep-mode shift, and voltage mask.
  - `struct da9055_mode_reg` stores mode register, mask, and shift.
- `struct da9055_regulator_info` contains a regulator descriptor and the register-layout structures.
- `struct da9055_regulator` stores the parent `struct da9055`, selected static info, registered regulator device, and `reg_rselect` GPIO-selection state.
- `DA9055_BUCK()` and `DA9055_LDO()` construct descriptors with OF match names, `regulators` node, voltage linear metadata, enable register/mask, current-limit table for bucks, and register layout metadata.
- `da9055_buck_ops` supports mode, current limit, voltage selector, enable/disable, suspend voltage, suspend enable/disable, and suspend mode callbacks.
- `da9055_ldo_ops` supports LDO mode, voltage selector, enable/disable, and suspend operations.

## Control Flow

- Probe allocates per-regulator state, obtains the parent DA9055 object and platform data, finds metadata by `pdev->id`, sets the regmap-backed config, optionally attaches platform init data, initializes GPIO mux behavior, registers the regulator, and optionally requests the LDO5/LDO6 over-current IRQ.
- `find_regulator_info()` linearly searches `da9055_regulator_info[]` for a descriptor ID matching `pdev->id`.
- Buck mode get/set maps DA9055 hardware mode fields to `REGULATOR_MODE_FAST`, `REGULATOR_MODE_NORMAL`, and `REGULATOR_MODE_STANDBY`.
- LDO mode get/set uses the sleep bit in voltage register set B, mapping standby to sleep and normal/fast to sync.
- Voltage selector get reads the control register to determine active set A or B, then reads the corresponding voltage register and masks the selector.
- Voltage selector set uses register set A when no register-select GPIO is configured; otherwise it reads the active A/B selection and writes the active voltage register.
- Suspend voltage writes register set B. If no register-select GPIO is configured, it first selects set B through the control register. Suspend enable/disable similarly select or deselect set B when software controls the selection.
- `da9055_gpio_init()` looks for optional `"regulator-enable"` and `"regulator-select"` GPIOs. If present, it configures regulator core enable GPIO handling and writes DA9055 GPI mux fields using platform data selections.
- `da9055_ldo5_6_oc_irq()` calls `regulator_notifier_call_chain()` with `REGULATOR_EVENT_OVER_CURRENT`.

## Dependencies

- DA9055 MFD headers provide register addresses, bit masks such as `DA9055_E_GPI_MASK`, `DA9055_V_GPI_MASK`, `DA9055_SEL_REG_A/B`, register-set constants, register read/update APIs, core data structures, and platform data.
- The driver uses GPIO descriptor APIs, platform device and IRQ APIs, regmap-backed regulator helpers, OF match metadata in descriptors, and regulator notifier support.
- Platform data is required by the GPIO mux path for `reg_ren[]`, `reg_rsel[]`, and optional init constraints.

## Integration Points

- The DA9055 MFD parent supplies `struct da9055`, regmap, device, IRQ resources, and optional platform data.
- The regulator core uses descriptor operations for enable/disable, mode, current limit, voltage selection, and suspend state.
- Device tree regulator nodes can match descriptor names such as `BUCK1`, `BUCK2`, `LDO1`, and `LDO6` under a `regulators` node.
- Optional GPIOs integrate board-level GPI pins with DA9055 hardware muxing and regulator core enable GPIO control.
- Over-current IRQs for LDO5/LDO6 integrate PMIC interrupts with regulator notifier consumers and system-critical handling in the core.

## Risks

- `da9055_gpio_init()` dereferences `pdata` for GPIO mux selections when optional GPIOs exist. If platform data is absent but GPIOs are described, probe can dereference a null pointer.
- `regulator->reg_rselect` is not explicitly initialized before GPIO setup. The code compares it against `NO_GPIO`, so correctness depends on zero-initialized memory matching the intended enum value.
- Mode setters do not reject unsupported mode values explicitly; unrecognized modes leave `val = 0` and still update the register.
- Voltage register A/B behavior is subtle. When register selection is externally controlled by GPIO, software writes only the currently selected set, so suspend and active voltages can depend on board GPIO state.
- Only LDO5 and LDO6 have over-current IRQ handling; other regulators rely on other mechanisms or have no event reporting in this driver.
- IRQ request treats `-EBUSY` as non-fatal, which can hide missing over-current reporting if another handler already owns the line.

## Test and Build Signals

- Build signals require DA9055 MFD APIs and constants, GPIO descriptor APIs, IRQ support, regulator core, regmap helpers, and OF regulator support.
- Probe tests should cover all eight regulator IDs, invalid IDs, missing platform data, optional GPIO combinations, and LDO5/LDO6 IRQ presence/absence.
- Runtime tests should verify buck mode mapping, LDO mode mapping, current-limit table use, set A/B voltage selector reads/writes, suspend voltage and set selection, enable GPIO handoff to the regulator core, and over-current notifier emission.
- Board integration should confirm platform `reg_ren[]`/`reg_rsel[]` values match hardware wiring and that DT GPIO property names align with the names this driver requests.
