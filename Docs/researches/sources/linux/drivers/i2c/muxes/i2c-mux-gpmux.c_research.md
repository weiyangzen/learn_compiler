# Research: sources/linux/drivers/i2c/muxes/i2c-mux-gpmux.c

## Purpose

This driver connects the generic Linux mux-controller subsystem to the I2C mux core. It creates an I2C child adapter per OF child node and selects channels through a `struct mux_control`.

## Important APIs/Data Structures

- `struct mux` stores the mux-controller handle and a `do_not_deselect` flag.
- `i2c_mux_select` calls `mux_control_select` and records whether deselect should be skipped after a failed select.
- `i2c_mux_deselect` calls `mux_control_deselect` unless select failed.
- `mux_parent_adapter` parses the `i2c-parent` phandle and obtains the parent adapter.
- The OF compatible is `i2c-mux`; the platform driver name is `i2c-mux-gpmux`.

## Control Flow

- Probe requires an OF node, allocates driver state, obtains the unnamed mux control, resolves the parent adapter, and counts child nodes.
- It allocates an I2C mux core with select and deselect callbacks, stores private state, and honors an optional `mux-locked` property.
- Each child node must have a `reg` property that is less than the number of states advertised by the mux controller.
- A child adapter is added for every valid child channel.
- On remove or probe failure, adapters are deleted and the parent adapter reference is released.

## Dependencies

- Generic I2C mux core and generic mux consumer API.
- Device-tree parsing and child `reg` properties.
- Parent I2C adapter lookup through OF.

## Integration Points

- Platform firmware supplies the mux controller reference using standard mux-controller bindings and downstream I2C child nodes.
- Downstream devices attach to the adapters created by `i2c_mux_add_adapter`.
- The optional `mux-locked` property changes lock semantics in the mux core.

## Risks

- Invalid child `reg` values relative to `mux_control_states` abort probe.
- A select failure suppresses deselect once, so the mux controller state must remain consistent after failed selection.
- The number of mux adapters is based on child count, not controller state count; missing children produce no adapter for those states.
- Only OF probing is supported.

## Test/Build Signals

- Build signal: `CONFIG_I2C_MUX_GPMUX` selects `MULTIPLEXER` and requires OF.
- Probe signal: logs an `N-port mux` message on the parent adapter.
- Runtime signal: transfers select and deselect the matching mux-controller state.
- Negative signal: missing `i2c-parent`, missing child `reg`, or out-of-range channel returns probe errors.
