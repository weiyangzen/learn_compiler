# Research: sources/linux/include/linux/platform_data/i2c-mux-gpio.h

## Purpose
This header defines platform data for an I2C mux selected by GPIO lines. It describes parent bus, child bus numbering, mux position values, idle behavior, and settling delay.

## Important APIs/data structures
- `I2C_MUX_GPIO_NO_IDLE` marks absence of a special idle state.
- `struct i2c_mux_gpio_platform_data` contains parent adapter number, base child bus number, an array of GPIO bitmask values, number of positions, idle bitmask, and `settle_time` after switching.

## Control flow
The mux driver creates one child I2C adapter per value. Before a transfer on a child bus, it writes the corresponding GPIO bitmask, waits the settle time, performs the transfer, and optionally writes the idle bitmask afterward.

## Dependencies
The header is self-contained apart from standard integer types. Actual GPIO resources are described outside this structure.

## Integration points
Board setup, GPIO mux-control lines, I2C mux core, and downstream I2C devices integrate through this pdata.

## Risks
`values` must contain exactly `n_values` meaningful bitmasks and match the physical select-line polarity/order. Incorrect idle handling can disconnect active devices or leave a shared bus in the wrong state. `base_nr` collisions are possible when static bus numbers are used.

## Test/build signals
Build signals include i2c-mux-gpio driver compilation. Runtime validation should enumerate child adapters, select each mux position, access known downstream devices, and confirm idle-state behavior.
