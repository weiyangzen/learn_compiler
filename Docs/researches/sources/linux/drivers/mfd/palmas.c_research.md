# Research: sources/linux/drivers/mfd/palmas.c

## Purpose

This file is the TI Palmas/TWL603x/TPS659x PMIC-family MFD core. It creates regmaps for multiple I2C slave addresses, configures shared interrupt handling, interprets pad mux and power-control platform data or DT properties, populates child devices, and optionally provides system power-off.

## Important APIs/Data Structures

- `palmas_regmap_config[]` describes three 8-bit regmaps for the PMIC client address range.
- `palmas_irqs[]`, `tps65917_irqs[]`, `palmas_irq_chip`, and `tps65917_irq_chip` define variant-specific interrupt maps.
- `palmas_ext_control_req_config()` is an exported helper that maps external requestor controls into resource assignment registers and unmasks the corresponding PREQ bit.
- `struct palmas_driver_data` selects feature flags and the IRQ chip per compatible.
- Global `palmas_dev` backs the optional `palmas_power_off()` callback.

## Control Flow

- `palmas_i2c_probe()` obtains platform data directly or builds it from DT with `palmas_dt_to_pdata()`.
- Probe allocates `struct palmas`, stores the primary client, creates dummy I2C clients for additional slave addresses, and initializes one regmap per client.
- If an IRQ exists, it configures polarity from the IRQ trigger, switches interrupts to clear-on-read, and registers the selected regmap IRQ chip.
- Probe writes or reads pad mux registers, derives GPIO/PWM/LED mux state, writes `PALMAS_POWER_CTRL`, and then populates DT children with `devm_of_platform_populate()`.
- If DT marks the device as a system power controller and no `pm_power_off` is installed, probe assigns `palmas_power_off()`.
- Removal unregisters dummy I2C clients, removes the IRQ chip, and clears the power-off hook if owned.

## Dependencies

- Depends on I2C, regmap, regmap-irq, OF platform population, MFD core, IRQ trigger metadata, and Palmas-family register definitions from `<linux/mfd/palmas.h>`.
- Uses DT compatibles `ti,palmas`, `ti,tps659038`, and `ti,tps65917` for driver data.
- Child device behavior is expected to come from DT child nodes rather than explicit MFD cells in this file.

## Integration Points

- Regulator and other Palmas child drivers consume `struct palmas` state and regmaps through the MFD parent.
- DT properties `ti,mux-pad1`, `ti,mux-pad2`, `ti,power-ctrl`, `ti,system-power-controller`, and `ti,palmas-override-powerhold` affect muxing and shutdown.
- `palmas_ext_control_req_config()` is used by consumers that need external requestor sleep/enable control.
- The IRQ domain created by `regmap_add_irq_chip()` supplies child interrupt resources.

## Risks

- Multi-address I2C setup has partial-unwind paths; failures after dummy creation must release clients correctly.
- IRQ setup is skipped if `i2c->irq` is missing, which leaves children without interrupt support but still allows probe to continue.
- Pad mux interpretation is register-bit specific and directly affects whether GPIO, PWM, or LED functions are considered available.
- `pm_power_off` is a global singleton; ownership must be cleared only when this driver installed it.
- `palmas_ext_control_req_config()` silently ignores unsupported IDs or non-external controls, which can hide incorrect caller assumptions.

## Test/Build Signals

- Build signal: exported `palmas_ext_control_req_config()` must link for regulator or PMIC consumers.
- Probe signal: successful regmap creation across all `PALMAS_NUM_CLIENTS` and info logs showing GPIO/PWM/LED mux state.
- IRQ signal: child interrupts should appear from the regmap IRQ domain when a board supplies a valid IRQ line.
- Poweroff signal: DT systems with `ti,system-power-controller` should invoke `palmas_power_off()` and clear `DEV_ON`.
