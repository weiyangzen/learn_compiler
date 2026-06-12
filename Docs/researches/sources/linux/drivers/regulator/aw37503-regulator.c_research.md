# Research: sources/linux/drivers/regulator/aw37503-regulator.c

## Purpose

`aw37503-regulator.c` implements the AWINIC AW37503 dual-output display bias regulator. It registers positive and negative voltage outputs, supports voltage selection, optional per-output enable GPIOs, and active discharge through the APPS register.

## Important APIs and Data Structures

- `struct aw37503_reg_pdata` stores an optional enable GPIO and cached GPIO enable state per output.
- `struct aw37503_regulator` owns the device pointer and two per-output pdata slots.
- `aw37503_regulator_ops` provides enable, disable, is-enabled, voltage list/map/get/set, and active-discharge callbacks.
- `aw_regs_desc[]` defines `aw37503-outp` and `aw37503-outn`, both 4.0 V to 6.0 V in 100 mV steps.
- `aw37503_regmap_config` blocks access to an invalid register hole between `CONTROL` and `WPRTEN`.

## Control Flow

Probe allocates driver state, initializes an I2C regmap, stores client data, fills a shared regulator config, and registers both descriptors. Each descriptor's `of_parse_cb` attempts to get an optional `enable` GPIO from that regulator's OF node. Probe deferral is propagated; other GPIO errors are ignored so the output is treated as always enabled by `is_enabled()`.

Enable sets the GPIO high when present and caches the state. If regulator constraints request active discharge disabled, enable clears the active-discharge bit because the hardware automatically enables discharge on output enable. Disable sets the GPIO low and updates the cached state.

## Dependencies

- I2C and regmap support for AW37503 registers.
- Device-tree compatible `awinic,aw37503`.
- Optional regulator child `enable` GPIOs.
- Regulator framework active-discharge and voltage selector helpers.

## Integration Points

- Registers as I2C driver `aw37503`.
- Exposes OF regulator matches `outp` and `outn`.
- Uses `vin` as the supply name for both outputs.

## Risks

- The source listing contains a duplicated `static const struct of_device_id aw37503_of_match[] = {` line, which is a compile-time syntax error unless the local tree is patched elsewhere.
- Absent or invalid GPIOs other than probe defer are ignored, and `is_enabled()` then reports enabled unconditionally.
- Enable/disable state is cached from GPIO writes rather than read back from hardware.
- Active discharge behavior depends on constraints being available and on hardware side effects after enable.

## Test and Build Signals

- Built as the `aw37503` I2C regulator driver.
- Compile should immediately detect the duplicated OF match declaration in the listed source.
- Runtime tests should cover both outputs, voltage selector boundaries, optional GPIO present/absent/deferred cases, active-discharge-on and active-discharge-off constraints, and regmap access-table blocking.
