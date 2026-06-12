# Research: sources/linux/drivers/i2c/muxes/i2c-mux-pinctrl.c

## Purpose
This platform driver implements an I2C mux where selecting a downstream bus means switching pinctrl states instead of programming an I2C register or GPIO expander.

## Important APIs/Data Structures
- `struct i2c_mux_pinctrl` stores a pinctrl handle and a flexible array of `struct pinctrl_state *`.
- `i2c_mux_pinctrl_select()` selects the state associated with the channel number.
- `i2c_mux_pinctrl_deselect()` selects the final `idle` state when such a state is present.
- `i2c_mux_pinctrl_parent_adapter()` resolves the `i2c-parent` phandle to the upstream adapter.
- `i2c_mux_pinctrl_root_adapter()` checks whether pinctrl settings share the same I2C root adapter.

## Control Flow
Probe counts `pinctrl-names`, gets the parent adapter from `i2c-parent`, allocates an `i2c_mux_core` with one state slot per name, obtains pinctrl, and resolves each named state. If a state named `idle` exists, it must be last and becomes the deselect target rather than a child adapter. The driver marks the mux as locked only if every pinctrl state resolves to the same root adapter as the parent. It then registers adapters for all non-idle states. Remove deletes mux adapters and drops the parent adapter reference.

## Dependencies
- Platform device and OF properties, especially `compatible = "i2c-mux-pinctrl"`, `pinctrl-names`, and `i2c-parent`.
- Pinctrl consumer APIs and the internal pinctrl core setting list used to infer root adapters.
- I2C mux core for child adapter creation.

## Integration Points
- Connects OF-described pinctrl states to I2C adapter multiplexing.
- Uses `muxc->mux_locked` to tell the I2C mux core whether parent/root locking can be optimized for this mux topology.
- Treats an optional `idle` pinctrl state as a deselect state and deliberately does not expose it as an I2C adapter.

## Risks
- The code includes `../../pinctrl/core.h` and inspects pinctrl settings, so it is coupled to pinctrl internals.
- The `idle` state must be last; otherwise probe fails.
- Probe defers until the parent I2C adapter is available.
- Incorrect pinctrl state definitions can silently select the wrong physical pins for a channel.

## Test/Build Signals
- Build with I2C mux and pinctrl support plus OF enabled.
- Probe should create one child adapter for each non-idle pinctrl state.
- Test channel selection with real pinmux transitions and confirm remove path releases the parent adapter.
