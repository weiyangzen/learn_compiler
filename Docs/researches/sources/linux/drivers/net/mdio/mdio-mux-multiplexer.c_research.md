# Research: sources/linux/drivers/net/mdio/mdio-mux-multiplexer.c

## Purpose
Implements an MDIO bus mux provider backed by the kernel generic mux consumer subsystem.

## Important APIs/Data Structures
`struct mdio_mux_multiplexer_state` stores the `mux_control`, whether a deselect is pending, and the mux handle. The switch callback calls `mux_control_deselect` and `mux_control_select`.

## Control Flow
Probe obtains a mux control, stores state, and initializes MDIO child buses with `mdio_mux_init`. Switching skips unchanged selections, optionally deselects the previous mux state, selects the desired child, and records whether deselect is needed later. Remove uninitializes child buses and deselects if a selection is active.

## Dependencies
Depends on MDIO mux core, generic mux consumer APIs, platform devices, and OF-described mux wiring.

## Integration Points
Matched by `mdio-mux-multiplexer`. It lets board descriptions reuse generic mux controllers for MDIO bus selection.

## Risks
Switch failure leaves `do_deselect` false and may leave hardware state unchanged. Deselect/select semantics depend on the mux provider. Child `reg` values must correspond to mux states.

## Test/Build Signals
Build under `CONFIG_MDIO_BUS_MUX_MULTIPLEXER`. Runtime signals include mux control acquisition, child bus creation, select/deselect calls during PHY access, and deselect on driver remove.
