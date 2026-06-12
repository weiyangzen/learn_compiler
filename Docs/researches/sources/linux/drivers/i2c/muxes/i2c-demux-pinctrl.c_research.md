# Research: sources/linux/drivers/i2c/muxes/i2c-demux-pinctrl.c

## Purpose

This driver implements a pinctrl-based I2C demultiplexer. Unlike a normal mux that selects among downstream buses, it exposes one logical adapter and switches which upstream I2C master owns it at runtime.

## Important APIs/Data Structures

- `struct i2c_demux_pinctrl_chan` stores a parent OF node, active parent adapter, and OF changeset.
- `struct i2c_demux_pinctrl_priv` stores current channel, channel count, bus name, the current logical adapter, dynamic algorithm, and channel array.
- `i2c_demux_master_xfer` forwards transfers to the currently active parent adapter through `__i2c_transfer`.
- `i2c_demux_activate_master`, `i2c_demux_deactivate_master`, and `i2c_demux_change_master` manage master switching.
- Sysfs attributes `available_masters` and `current_master` expose and control active master selection.

## Control Flow

- Probe requires at least two `i2c-parent` phandles and an `i2c-bus-name`, allocates per-channel changesets that set parent status to `ok`, and activates channel 0.
- Activation applies the channel changeset, gets the parent adapter, selects a pinctrl state named by `i2c-bus-name` if pinctrl states exist, fills the logical adapter from the parent, and registers it.
- Deactivation unregisters the logical adapter, drops the parent reference, reverts the OF changeset, and clears current state.
- Writing a new `current_master` sysfs value deactivates the current master and activates the selected one.
- Remove deletes sysfs files, deactivates the current master, releases OF node references, and destroys changesets.

## Dependencies

- Device tree phandles, dynamic OF changesets, and `OF_DYNAMIC`.
- Pinctrl consumer API and runtime PM no-callback setup.
- I2C adapter registration and unlocked transfer forwarding.
- Sysfs device attributes for runtime switching.

## Integration Points

- Device tree names the candidate parent adapters and the pinctrl state to use for the logical bus.
- The logical adapter appears as a normal I2C adapter while one parent is active.
- Userspace can inspect and switch active masters through the driver's sysfs attributes.

## Risks

- Switching masters removes and recreates the logical adapter, so clients on it must tolerate bus disappearance.
- OF changesets that mark parent adapters available must be reverted reliably or firmware state stays modified.
- Pinctrl state lookup uses `i2c-bus-name`; a mismatch blocks activation.
- The driver forwards only I2C master transfers, not SMBus-specific callbacks.
- Runtime sysfs switching can disrupt active users if not coordinated.

## Test/Build Signals

- Build signal: requires `PINCTRL`, `OF`, and `OF_DYNAMIC` through Kconfig.
- Probe signal: channel 0 activation registers an `i2c-demux` adapter.
- Sysfs signal: `available_masters` lists channel indices and OF nodes; `current_master` changes the active adapter.
- Negative signal: fewer than two parents, missing bus name, failed pinctrl state, or missing adapter returns probe or store errors.
