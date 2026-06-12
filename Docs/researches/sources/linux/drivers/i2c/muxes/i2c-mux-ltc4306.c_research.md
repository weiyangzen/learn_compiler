# Research: sources/linux/drivers/i2c/muxes/i2c-mux-ltc4306.c

## Purpose

This I2C client driver supports Analog Devices/Linear Technology LTC4305 and LTC4306 I2C mux/switch chips. It registers mux child adapters and, for LTC4306, exposes the chip's GPIO pins through gpiolib.

## Important APIs/Data Structures

- `struct chip_desc` describes channel count and GPIO count for LTC4305/LTC4306 variants.
- `struct ltc4306` stores the regmap, GPIO chip, and chip descriptor.
- Regmap covers status, config, mode, and switch registers.
- `ltc4306_select_mux` sets one switch bit for the selected channel; `ltc4306_deselect_mux` disconnects all channels.
- GPIO callbacks implement get, set, direction, and open-drain/push-pull configuration.
- Device IDs and OF matches identify `ltc4305` and `ltc4306`.

## Control Flow

- Probe resolves the chip descriptor from OF match data or I2C ID, checks `i2c-mux-idle-disconnect`, and allocates a locked mux core.
- It initializes an I2C regmap, optionally toggles an `enable` GPIO, writes the switch register to verify presence and disconnect channels, then writes config bits for optional upstream/downstream accelerators.
- LTC4306 GPIO support initializes a `gpio_chip`, defaults GPIO mode to inputs, and registers it with devm cleanup.
- The driver adds one child adapter per chip channel and logs the count.
- Remove deletes all mux child adapters.

## Dependencies

- I2C mux core, I2C client framework, regmap over I2C, GPIO consumer and provider APIs, OF/device-property APIs.
- Optional firmware properties `i2c-mux-idle-disconnect`, `ltc,downstream-accelerators-enable`, `ltc,upstream-accelerators-enable`, and `enable` GPIO.

## Integration Points

- Downstream I2C devices are enumerated below the adapters created for each LTC channel.
- GPIO consumers can use the LTC4306 GPIOs once the gpiochip is registered.
- The mux core wraps downstream transfers with register writes to the switch register.

## Risks

- Register-write failure during probe is treated as absent hardware.
- Channel selection uses `BIT(7 - chan)`, so descriptor channel counts must match hardware register layout.
- GPIO register bit mapping is chip-specific and only valid for variants with `num_gpios`.
- Idle disconnect changes bus behavior after every transfer; clients may rely on persistent channel selection if not configured.

## Test/Build Signals

- Build signal: `CONFIG_I2C_MUX_LTC4306` selects `GPIOLIB` and `REGMAP_I2C`.
- Probe signal: switch register write succeeds, config register is programmed, and the expected number of adapters are registered.
- GPIO signal: LTC4306 exposes two GPIOs with direction and drive-mode support.
- Negative signal: missing or failing regmap, failed enable GPIO, or switch write failure returns probe errors.
