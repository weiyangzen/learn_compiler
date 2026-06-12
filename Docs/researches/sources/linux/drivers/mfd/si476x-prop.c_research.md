# Research: sources/linux/drivers/mfd/si476x-prop.c

## Purpose

This file exposes the Silicon Labs SI476x property space as a Linux regmap. It validates property IDs by chip revision, rejects writes to revision-specific read-only properties, and routes regmap reads and writes through SI476x core command helpers.

## Important APIs/Data Structures

- `struct si476x_property_range` describes inclusive valid property intervals.
- `si476x_core_is_valid_property_a10()`, `_a20()`, and `_a30()` encode the revision-specific property allowlists.
- `si476x_core_is_readonly_property()` blocks writes to properties that are readable but not writable on older revisions.
- `si476x_core_regmap_readable_register()` and `si476x_core_regmap_writable_register()` are regmap access predicates.
- `si476x_core_regmap_read()` and `si476x_core_regmap_write()` call `si476x_core_cmd_get_property()` and `si476x_core_cmd_set_property()`.
- `devm_regmap_init_si476x()` is the exported integration API for the SI476x core.

## Control Flow

`devm_regmap_init_si476x()` builds a devres-managed regmap attached to the I2C client device, with 16-bit registers and 16-bit values. When regmap clients access a register, the readable/writable callbacks recover `struct si476x_core` from I2C client data and check the property against revision-specific validators. Reads issue a GET_PROPERTY command and store the returned value; writes issue SET_PROPERTY.

## Dependencies

The file depends on `<linux/mfd/si476x-core.h>` for `struct si476x_core`, revision constants, and command helpers. It also depends on I2C client data, regmap custom bus callbacks, `ARRAY_SIZE()`, and `REGCACHE_MAPLE`.

## Integration Points

The SI476x core driver calls `devm_regmap_init_si476x()` after it knows the chip revision and has stored the core object on the I2C client. Child function drivers can then use the resulting regmap to access validated properties without issuing SI476x commands directly.

## Risks

The validators use `BUG_ON()` if `core->revision` is unset or outside A10-A30, so incorrect probe ordering can panic instead of failing gracefully. The property tables are hard-coded and must track datasheet changes; missing a valid property makes it invisible to regmap clients. `max_register` is fixed at `0x4003`, while some allowlists include sparse ranges, so the access predicates are the real safety boundary.

## Test/Build Signals

Build coverage should confirm the SI476x MFD header exports all revision and command symbols used here. Runtime signals include successful regmap initialization, successful reads of valid properties for each supported revision, rejected accesses to invalid or read-only properties, and command-level error propagation from GET_PROPERTY and SET_PROPERTY.
