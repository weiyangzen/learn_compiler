# Research: sources/linux/drivers/net/dsa/xrs700x/xrs700x.h

## Purpose

This header defines the common XRS700x driver state shared by the DSA core and bus frontends. It exposes chip metadata, per-port counter state, the main private structure, and lifecycle helpers used by I2C/MDIO transport drivers.

## Important APIs/Data Structures

- `struct xrs700x_info` stores expected device ID, display name, and port count for one chip variant.
- Extern declarations for `xrs7003e_info`, `xrs7003f_info`, `xrs7004e_info`, and `xrs7004f_info` are used as OF match data.
- `struct xrs700x_port` stores a MIB mutex, accumulated MIB data array, stats64 snapshot, and `u64_stats_sync`.
- `struct xrs700x` stores the DSA switch, device, transport-private pointer, regmap, regmap fields for port state/speed, delayed MIB work, and per-port array.
- Public helpers allocate, register, remove, and shutdown a switch instance.

## Control Flow

- A transport driver includes this header, calls `xrs700x_switch_alloc()` with its device and private bus pointer, initializes `priv->regmap`, then calls `xrs700x_switch_register()`.
- The common core fills `struct xrs700x_port` entries during registration and uses the regmap fields throughout DSA callbacks.
- Remove/shutdown helpers are called by transport driver callbacks and delegate into DSA unregister/shutdown paths.

## Dependencies

- Includes Linux device, mutex, regmap, workqueue, `u64_stats_sync`, and UAPI link headers.
- Depends on DSA types such as `struct dsa_switch` through included headers in implementation context.
- Regmap is mandatory because all transport implementations expose hardware registers through `struct regmap`.

## Integration Points

- `xrs700x.c` implements the extern chip info objects and lifecycle helpers.
- `xrs700x_i2c.c` uses this header to allocate the common state and bind it to an I2C regmap.
- The MDIO frontend, although outside this work item, is also wired through these declarations.
- OF match `.data` values should point to one of the exported `struct xrs700x_info` objects.

## Risks

- `struct xrs700x` assumes a transport populates `regmap` before registration; missing that causes all core register operations to fail.
- `ports` is allocated after chip detection determines `ds->num_ports`, so users must not access per-port state before registration.
- MIB data lifetime is devm-managed through the common device; transport drivers must keep the device lifetime aligned with DSA registration.
- Changing shared struct fields affects all transport modules.

## Test/Build Signals

- Build signal: common core and bus frontends should compile against this header with no incomplete-type issues.
- Probe signal: transport drivers should allocate a non-NULL `struct xrs700x`, set `regmap`, and register successfully.
- Runtime signal: DSA callbacks should find initialized regmap fields and per-port MIB storage after `xrs700x_switch_register()`.

