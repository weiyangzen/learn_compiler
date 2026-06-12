# Research: sources/linux/drivers/i2c/muxes/i2c-mux-mule.c

## Purpose

This platform driver supports the Theobroma Systems Mule MCU's I2C device mux. It selects emulated downstream devices by writing a configuration register in the parent Mule regmap and exposes supported devices as I2C mux child adapters.

## Important APIs/Data Structures

- `struct mule_i2c_reg_mux` stores the parent regmap.
- `MULE_I2C_MUX_CONFIG_REG` is the selection register at `0xff`.
- `MULE_I2C_MUX_DEFAULT_DEV` is the default device value `0x0`.
- `mule_i2c_mux_select` writes the selected device value to the config register.
- `mule_i2c_mux_deselect` returns selection to the default device.
- `mule_i2c_mux_remove` is registered as a devm cleanup action to delete adapters and deselect.

## Control Flow

- Probe counts OF child nodes, obtains the parent I2C client and parent regmap, and allocates a locked mux core.
- It writes the default selection and reads it back to detect old firmware that accepts writes but does not update the config register.
- Cleanup is registered with `devm_add_action_or_reset` before child adapters are added.
- For each child node, the driver reads `reg`; old firmware only allows device 0, while newer firmware is probed by attempting to select the requested device before adding an adapter.
- Probe deselects back to the default device after adding supported adapters.

## Dependencies

- Parent Mule device must provide an I2C regmap.
- Generic I2C mux core, OF child iteration, I2C client parentage, and device-managed cleanup.
- Kconfig depends on OF and `SENSORS_AMC6821`.

## Integration Points

- Mule firmware exposes multiple emulated devices, and each child OF node becomes an I2C mux channel when supported.
- Downstream drivers bind to devices under the adapters created for each Mule device selector.
- Firmware compatibility is handled by readback and per-device selection attempts.

## Risks

- Old firmware silently supports only default device 0; nonzero child nodes are skipped with warnings.
- The mux relies on a parent regmap from another driver, so probe order and parent binding matter.
- Failed per-child selection skips or aborts depending on the failure point.
- Deselect assumes writing default device is always safe.

## Test/Build Signals

- Build signal: enabled by `CONFIG_I2C_MUX_MULE` with OF and Mule-related dependencies.
- Probe signal: readback from config register distinguishes old versus mux-capable firmware.
- Runtime signal: transfers through child adapters write their `reg` value to config register and deselect afterward.
- Negative signal: missing parent regmap or missing child `reg` returns probe errors.
