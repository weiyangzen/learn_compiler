# Research: sources/linux/drivers/regulator/cros-ec-regulator.c

## Purpose

`cros-ec-regulator.c` exposes ChromeOS Embedded Controller-managed voltage regulators to the Linux regulator framework. The hardware control plane lives in the EC; this platform driver translates regulator core operations into EC commands for enable, disable, enabled-state query, voltage query, voltage range setting, and voltage enumeration.

## Important APIs and Data Structures

- `struct cros_ec_regulator_data` owns the per-regulator descriptor, registered `struct regulator_dev`, parent `struct cros_ec_device`, EC regulator index, dynamically copied millivolt voltage table, and voltage count.
- EC command payloads used by operations include `ec_params_regulator_enable`, `ec_params_regulator_is_enabled`, `ec_response_regulator_is_enabled`, `ec_params_regulator_get_voltage`, `ec_response_regulator_get_voltage`, `ec_params_regulator_set_voltage`, `ec_params_regulator_get_info`, and `ec_response_regulator_get_info`.
- `cros_ec_regulator_voltage_ops` maps regulator core operations to EC-backed callbacks:
  - `.enable`/`.disable` send `EC_CMD_REGULATOR_ENABLE`.
  - `.is_enabled` sends `EC_CMD_REGULATOR_IS_ENABLED`.
  - `.list_voltage` reads the copied table.
  - `.get_voltage` sends `EC_CMD_REGULATOR_GET_VOLTAGE`.
  - `.set_voltage` sends `EC_CMD_REGULATOR_SET_VOLTAGE`.
- The descriptor is mostly populated at probe time: owner, voltage type, ops, `supply_name = "vin"`, EC-provided name, and EC-provided `n_voltages`.

## Control Flow

- Probe allocates `cros_ec_regulator_data`, gets the EC device from the parent driver data, obtains init constraints from `of_get_regulator_init_data()`, reads the regulator index from the node's `reg` property, and fills the base descriptor.
- `cros_ec_regulator_init_info()` sends `EC_CMD_REGULATOR_GET_INFO` for the selected index. It clamps `num_voltages` to the EC response array capacity, duplicates the millivolt table into managed memory, stores `desc.n_voltages`, null-terminates the returned name defensively, and duplicates the name into managed memory for `desc.name`.
- Probe registers the descriptor with `devm_regulator_register()`, passing init data, the OF node, and driver data.
- Enable and disable create small command structs with `.index` and `.enable` set to `1` or `0`, then call `cros_ec_cmd()`.
- `cros_ec_regulator_set_voltage()` converts the requested microvolt range into an inclusive millivolt range by rounding the lower bound up and upper bound down. If no exactly millivolt-representable value can exist, it returns `-EINVAL` before sending the EC command.
- Voltage list/get return values are converted from mV to uV for the regulator core.

## Dependencies

- ChromeOS EC protocol headers and the parent EC device are required for `cros_ec_cmd()` and command IDs.
- The driver depends on platform device infrastructure, OF regulator parsing, managed allocation, and the regulator framework.
- Device tree must provide a `"google,cros-ec-regulator"` compatible node with a `reg` property identifying the EC regulator index.

## Integration Points

- The parent ChromeOS EC MFD/platform device provides `struct cros_ec_device` through `dev_get_drvdata(dev->parent)`.
- The regulator core calls into this driver through a dynamically populated `struct regulator_desc`.
- The node's `vin` supply name lets regulator core resolve the upstream input regulator if present in DT.
- EC firmware provides the actual regulator name and voltage table, so Linux-visible capabilities are firmware-defined at probe time.

## Risks

- Probe assumes `dev_get_drvdata(dev->parent)` returns a valid EC device; a malformed parent relationship can lead to invalid command calls.
- `of_get_regulator_init_data()` returning `NULL` is treated as `-EINVAL`, so regulators without parseable init data do not register.
- Voltage setting does not return or update a selector; the EC chooses a voltage within the range. Consumers expecting selector feedback only get command success/failure.
- All voltage granularity is in whole mV. Sub-mV ranges are rejected when rounding makes `min_mV > max_mV`.
- The EC response voltage count is clamped to the compiled response array size; if firmware reports more values, the extras are silently ignored.
- Correct behavior depends on EC firmware command support and index stability.

## Test and Build Signals

- Build signals require ChromeOS EC protocol definitions, regulator core, OF support, and platform device support.
- Probe tests should cover missing `reg`, missing init data, EC info command failure, empty or oversized voltage lists, and name termination.
- Runtime tests should verify EC command payload indexes, enable/disable state transitions, voltage get conversion from mV to uV, voltage list bounds checking, and set-voltage rounding behavior.
- Integration tests should use DT with `vin` supply resolution and confirm async probe works after the parent EC device is bound.
