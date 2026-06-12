# Research: sources/linux/drivers/regulator/fixed.c

## Purpose

`fixed.c` implements the fixed-voltage regulator platform driver. It supports plain fixed regulators, regulators enabled by a clock, regulators represented by a generic power-domain performance state, optional enable GPIOs, DT/platform-data configuration, and optional under-voltage IRQ notification.

## Important APIs and Data Structures

- `struct fixed_voltage_data` stores the descriptor, registered `rdev`, optional enable clock, enable counter, and performance state.
- `struct fixed_dev_type` describes match-data capabilities: enable clock or performance state.
- `fixed_voltage_ops` is empty for plain fixed regulators.
- `fixed_voltage_clkenabled_ops` toggles `clk_prepare_enable()` / `clk_disable_unprepare()`.
- `fixed_voltage_domain_ops` toggles genpd performance state to the configured value or zero.
- `of_get_fixed_voltage_config()` parses DT constraints, voltage, startup/off-on delays, boot-on state, and `vin-supply`.
- `reg_fixed_get_irqs()` optionally requests an under-voltage IRQ.

## Control Flow

Probe allocates driver data, obtains fixed regulator configuration from DT or platform data, copies the supply name into the descriptor, chooses operations based on OF match data, obtains the enable clock or required OPP performance state if needed, fills enable/off-on delays and fixed voltage, optionally sets input supply name, obtains a nonexclusive optional enable GPIO, registers the regulator, stores driver data, and requests the optional under-voltage IRQ.

Clock-backed enable prepares/enables the clock and increments an internal counter; disable unprepares the clock and decrements. Domain-backed enable sets the parent device's performance state and increments the counter; disable resets performance state to zero. `reg_is_enabled()` reports whether the counter is nonzero. The IRQ handler sends `REGULATOR_EVENT_UNDER_VOLTAGE`.

## Dependencies

- Platform device, regulator core, OF regulator helpers, GPIO descriptors, clocks, PM domains, OPP performance-state helpers, and IRQ APIs.
- DT compatibles `regulator-fixed`, `regulator-fixed-clock`, and `regulator-fixed-domain`.
- Platform data from `linux/regulator/fixed.h` for non-DT users.

## Integration Points

- Platform driver name and alias `reg-fixed-voltage`, registered with `subsys_initcall()`.
- Can bind to helper-created devices from `fixed-helper.c`.
- Exposes optional input supply `vin`.
- Hands optional enable GPIO to regulator core rather than managing it in driver ops.
- Sends under-voltage regulator notifier events when an IRQ is provided.

## Risks

- Enable counters are manually updated only for clock/domain ops; failures after hardware state changes could desynchronize if future code changes are not careful.
- Enable GPIO is obtained with nonexclusive flags to support shared lines, which depends on identical GPIO configuration across users.
- DT fixed regulators with unequal min/max voltage are rejected.
- Optional IRQ treats `-EINVAL` from `fwnode_irq_get()` as absent; other firmware errors fail probe.
- `gpiod_get_optional()` is intentionally non-devm because regulator core owns the descriptor, so lifetime assumptions must remain aligned with core behavior.

## Test and Build Signals

- Build with and without OF, plus clock, PM domain, OPP, GPIO, IRQ, and regulator support as applicable.
- Probe tests should cover plain, clock-enabled, and domain-backed compatibles; DT and platform-data paths; and `vin-supply`.
- Runtime tests should exercise enable/disable/is_enabled for clock/domain variants and verify counter behavior.
- IRQ tests should simulate under-voltage and confirm notifier delivery.
