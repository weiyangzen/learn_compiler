# Research: sources/linux/drivers/i2c/muxes/i2c-mux-pca954x.c

## Purpose
This driver supports NXP PCA954x/PCA984x and compatible Maxim I2C mux/switch chips whose downstream channel selection is controlled by a single byte written over the parent I2C bus.

## Important APIs/Data Structures
- `struct chip_desc` records channel count, mux-vs-switch behavior, enable bits, IRQ capability, and optional I2C device identity.
- `struct pca954x` stores the selected chip descriptor, cached register value, idle policy, client, regulator, reset controls, and nested IRQ domain.
- `chips[]`, `pca954x_id[]`, and `pca954x_of_match[]` map I2C IDs and DT compatibles to concrete device capabilities.
- `pca954x_select_chan()` and `pca954x_deselect_mux()` are the callbacks passed to `i2c_mux_alloc()`.
- The `idle_state` device attribute exposes runtime control over leave-as-is, disconnect, or fixed idle channel behavior.

## Control Flow
Probe checks SMBus byte support, allocates an `i2c_mux_core`, enables `vdd`, handles reset, identifies the chip, reads idle policy properties, initializes the hardware register, sets up nested IRQs when supported, then registers one child adapter per channel. Channel selection writes the computed mux/switch register value only when it differs from the cached `last_chan`. Deselect either selects a fixed idle channel, writes zero for disconnect, or leaves the current channel active. Remove deletes the sysfs file, disables the regulator, tears down IRQ mappings, and removes child adapters. Resume re-runs hardware initialization.

## Dependencies
- I2C and I2C mux core: `i2c_mux_alloc()`, `i2c_mux_add_adapter()`, `__i2c_smbus_xfer()`.
- Device properties and OF matching for compatible strings and idle/maxim options.
- Regulator, reset controller, optional reset GPIO, IRQ domain, and nested IRQ APIs.
- `dt-bindings/mux/mux.h` for idle-state constants.

## Integration Points
- Exposes downstream channels as Linux I2C adapters.
- Optional nested IRQ domain maps per-channel interrupt bits to child IRQs.
- Device tree properties configure chip-compatible behavior, idle state, reset, supply, and Maxim enhanced mode flags.
- PM sleep resume verifies and restores the mux register state.

## Risks
- A stale `last_chan` cache after bus errors can cause the driver to skip a needed write; the code clears it on failed writes but depends on all state changes going through this driver.
- IRQ support depends on the chip encoding pending interrupt bits in the same byte read path used for channel state.
- Idle state changes are serialized with `i2c_lock_bus()`, but wrong fixed channel values can leave unexpected devices reachable.
- Device identity checks are only possible on parts with known identity data and tolerate `-EOPNOTSUPP`.

## Test/Build Signals
- Build with the PCA954x mux Kconfig option enabled and with I2C mux core support.
- Runtime probe should log registered multiplexed busses and create one adapter per channel.
- Useful tests include channel switching, idle-state sysfs writes, suspend/resume restoration, regulator/reset handling, and nested IRQ delivery on IRQ-capable parts.
