# Research: sources/linux/drivers/regulator/rtmv20-regulator.c

## Purpose
This file implements an I2C current regulator driver for the Richtek RTMV20 laser/LED switch. It exposes one current regulator named `rtmv20,lsw`, configures many timing/current/polarity properties, controls hardware enable through a required GPIO, and reports fault events through IRQ notifications.

## Important APIs/Data Structures
- `struct rtmv20_priv` stores device, regmap, required enable GPIO, and regulator device.
- `rtmv20_lsw_desc` describes a current regulator with current selector register `RTMV20_REG_LDCTRL1`, enable register `RTMV20_REG_ENCTRL`, and enable time.
- `rtmv20_properties_init()` maps Richtek firmware properties to register fields, including multi-byte big-endian fields.
- `rtmv20_irq_handler()` maps OTP, OCP, short/open/LBP failures to regulator notifier events.
- `rtmv20_regmap_config` uses maple cache, access filters, and volatile IRQ/status registers.

## Control Flow
Probe requires and asserts the enable GPIO so I2C is accessible, initializes regmap, validates vendor bits, applies property-derived configuration, switches regmap to cache-only and powers the hardware down, registers the current regulator, unmasks all events, and requests a threaded IRQ. Regulator enable reasserts hardware enable, waits for I2C access, syncs regcache, and enables the load switch. Disable turns off the regulator, marks cache dirty/cache-only, and deasserts hardware enable.

## Dependencies
The driver depends on I2C, required GPIO, regmap cache, interrupt support, firmware properties, regulator current-limit APIs, and system sleep PM helpers.

## Integration Points
The compatible is `richtek,rtmv20`. The I2C node must provide an `enable` GPIO and IRQ. It may also provide Richtek properties for pulse delay/width, FSIN, emergency strobe, low-battery protection, polarity, and current defaults.

## Risks
Probe requires an IRQ and enable GPIO; missing resources fail the driver. The IRQ handler reads but does not write-clear `RTMV20_REG_LDIRQ` in this file, so clearing may rely on hardware read-clear semantics. Property values are clamped, so out-of-range DT values do not fail but are silently bounded. Current limit selection uses `max_uA` and verifies it still satisfies `min_uA`.

## Test/Build Signals
Build with I2C, GPIO, regmap, IRQ, PM, and regulator support. Runtime tests should validate vendor ID, property clamping and multi-byte writes, cache sync after hardware re-enable, current-limit calculations, IRQ notification delivery, and suspend/resume IRQ wake handling.
