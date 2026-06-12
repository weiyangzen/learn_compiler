# Research: sources/linux/drivers/i2c/muxes/i2c-arb-gpio-challenge.c

## Purpose

This platform driver implements a GPIO-based I2C bus arbitration scheme using a challenge-and-response claim protocol between two masters. It exposes the arbitrated bus as a single-channel I2C mux adapter.

## Important APIs/Data Structures

- `struct i2c_arbitrator_data` stores `our_gpio`, `their_gpio`, and timing values for slew, retry, and total wait.
- `i2c_arbitrator_select` asserts the local claim GPIO and waits for the other master to release its claim.
- `i2c_arbitrator_deselect` deasserts the local claim GPIO after a transfer.
- `i2c_arbitrator_probe` parses OF data, obtains GPIOs and parent adapter, allocates an `I2C_MUX_ARBITRATOR` mux core, and adds one adapter.
- The OF compatible is `i2c-arb-gpio-challenge`.

## Control Flow

- Probe rejects missing device tree nodes and platform data, then allocates the mux core with one channel.
- It obtains `our-claim` as output-low and `their-claim` as input, rejects more than one other-master GPIO, reads optional timing properties, and resolves `i2c-parent` to an adapter.
- Channel selection repeatedly asserts `our_gpio`, waits for GPIO slew, polls `their_gpio` until a retry timeout, then releases and retries until the total wait timeout expires.
- Deselect releases `our_gpio` and waits for slew delay.
- Remove deletes the child adapter and drops the parent adapter reference.

## Dependencies

- Generic I2C mux core with arbitrator mode.
- GPIO consumer API and device-tree parsing.
- Timing helpers using jiffies, `udelay`, and `usleep_range`.
- Parent I2C adapter lookup via `of_get_i2c_adapter_by_node`.

## Integration Points

- Device tree provides `i2c-parent`, `our-claim-gpios`, `their-claim-gpios`, and optional timing properties.
- The mux core calls select/deselect around downstream I2C transfers.
- Downstream devices are enumerated on the single child adapter created by `i2c_mux_add_adapter`.

## Risks

- Only one competing master is supported; a second `their-claim` GPIO is rejected.
- Timing defaults may not match board-level GPIO propagation or peer firmware behavior.
- Failure to claim the bus returns `-EBUSY`, causing downstream transfers to fail.
- The arbitration protocol assumes both masters follow the same GPIO claim/release convention.

## Test/Build Signals

- Build signal: requires `CONFIG_I2C_ARB_GPIO_CHALLENGE`, `GPIOLIB`, `OF`, and I2C mux support.
- Probe signal: one mux adapter is added and parent adapter reference is held.
- Runtime signal: transfers succeed only when `their-claim` deasserts within `wait-free-us`.
- Negative signal: missing GPIOs, missing `i2c-parent`, or extra peer GPIO produce probe errors.
