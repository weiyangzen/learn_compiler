# Research: sources/linux/include/linux/i2c-mux.h

## Purpose
This header defines the I2C mux core interface for creating child adapters behind hardware multiplexers, gates, or bus arbitrators.

## Important APIs/Data Structures
`struct i2c_mux_core` stores the parent adapter, owning device, mode flags for locked/arbitrator/gate behavior, private data, `select` and `deselect` callbacks, adapter counts, and a flexible array of child adapter pointers. `i2c_mux_alloc()` allocates the core plus private storage. Flags are `I2C_MUX_LOCKED`, `I2C_MUX_ARBITRATOR`, and `I2C_MUX_GATE`. `i2c_mux_priv()` returns driver-private storage. `i2c_root_adapter()` finds the root adapter. `i2c_mux_add_adapter()` creates a child bus and `i2c_mux_del_adapters()` removes all children.

## Control Flow
A mux driver allocates a mux core, supplies select/deselect callbacks, and adds child adapters with channel IDs. During I2C transfers on a child bus, the mux core selects the channel, delegates the transfer through the parent path, and deselects as required. Locking behavior depends on the chosen flags.

## Dependencies
The header is kernel-only under `__KERNEL__` and depends on `linux/bitops.h`, I2C adapter types, and device core types.

## Integration Points
It integrates with I2C core adapter hierarchy, device-tree or platform mux drivers, nested muxes, arbitration/gating hardware, and address-space segmentation.

## Risks
Incorrect lock mode can deadlock nested muxes or allow concurrent channel changes during transfers. Missing deselect can leave the wrong bus segment active. Force-numbered adapters must avoid bus number collisions. Private data lifetime is tied to the mux core allocation.

## Test/Build Signals
Build mux drivers with locked, arbitrator, and gate modes. Runtime signals include child adapter creation, nested mux transfer routing, channel select/deselect ordering, bus locking behavior, and cleanup through `i2c_mux_del_adapters()`.
