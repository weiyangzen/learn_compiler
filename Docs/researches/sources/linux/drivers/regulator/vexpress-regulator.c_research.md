# Research: sources/linux/drivers/regulator/vexpress-regulator.c

## Purpose
This file implements regulator support for ARM Versatile Express configuration-controlled voltage rails. It exposes a continuous-voltage regulator backed by a vexpress configuration regmap.

## Important APIs and Data Structures
- `vexpress_regulator_get_voltage()` reads register offset 0 from the vexpress regmap.
- `vexpress_regulator_set_voltage()` writes the requested minimum voltage to register offset 0.
- `vexpress_regulator_ops_ro` exposes read-only voltage access when constraints do not include both min and max voltage.
- `vexpress_regulator_ops` exposes get and set voltage when board constraints permit voltage control.
- Probe creates a dynamic `struct regulator_desc` because the regulator name comes from the platform device name.

## Control Flow
Probe allocates a descriptor, initializes a vexpress config regmap, marks the descriptor as a continuous voltage regulator, and parses OF regulator constraints. It clears `apply_uV`, selects read-write ops only when both min and max constraints are present, then registers the regulator with the regmap.

Runtime voltage get and set are direct regmap read/write operations without selector translation.

## Dependencies
- VExpress configuration regmap support from `devm_regmap_init_vexpress_config()`.
- OF compatible `arm,vexpress-volt`.
- Regulator constraints in device tree to decide whether writes are allowed.
- Regulator framework continuous-voltage support.

## Integration Points
- Platform driver name is `vexpress-regulator`.
- Device name becomes the regulator descriptor name.
- The vexpress configuration layer abstracts the real transport to the platform controller.
- Consumers use normal regulator APIs while the hardware stores voltage in microvolts at register 0.

## Risks
- `set_voltage()` ignores `max_uV` and always writes `min_uV`; constraints must ensure this is acceptable.
- If min/max constraints are absent, the driver silently registers a read-only regulator.
- There is no enable/disable support, so consumers can only read or request voltage.
- The driver assumes the regmap value is already in microvolts.

## Test and Build Signals
- Build requires vexpress support, regmap, OF regulator parsing, and the regulator framework.
- Probe tests should cover constrained read-write and unconstrained read-only nodes.
- Runtime tests should verify regmap read/write values match expected microvolt units.
- Consumer tests should confirm unsupported enable or voltage-write paths fail as expected for read-only configurations.
