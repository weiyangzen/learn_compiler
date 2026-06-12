# Research: sources/linux/drivers/phy/phy-common-props.c

## Purpose
This file implements shared firmware-property helpers for PHY differential lane polarity. It lets PHY drivers retrieve per-mode `rx-polarity` and `tx-polarity` values by matching mode names, with default handling and supported-value validation.

## Important APIs/Data Structures
The internal `fwnode_get_u32_prop_for_name()` reads a u32 array property and an optional string-name array. Public exports are `phy_get_rx_polarity()`, `phy_get_tx_polarity()`, `phy_get_manual_rx_polarity()`, and `phy_get_manual_tx_polarity()`. Callers pass a firmware node, mode name, supported bit mask, default polarity, and output pointer. Supported values are encoded through `BIT(PHY_POL_*)`.

## Control Flow
Lookup first rejects a missing mode name. If the property is absent or the firmware node is absent, it returns the caller-provided default. If exactly one value exists and no usable name lookup applies, the single value is treated as a global default. Otherwise, property and names arrays must have identical lengths. The helper tries the requested mode name first and `"default"` second, allocates a temporary u32 array, reads all values, and returns the indexed entry. `phy_get_polarity_for_mode()` then checks the value against the supported mask and converts unsupported values to `-EOPNOTSUPP`.

## Dependencies
It depends on firmware-node/property APIs, slab allocation, printk diagnostics, and the public PHY common-property header. It exports GPL symbols for use by other kernel PHY drivers.

## Integration Points
Device-tree or software-node properties using `rx-polarity(-names)` and `tx-polarity(-names)` feed into this helper. Manual helpers are convenience wrappers for PHYs that support only normal and inverted polarity, while the lower-level RX/TX helpers allow custom defaults and `AUTO` support.

## Risks
Array shape validation is strict except for a single global property, so device-tree binding mistakes surface as probe/runtime errors. Temporary allocation can fail with `-ENOMEM`. The error path logs with firmware-node context, but callers still need to propagate failures correctly.

## Test/Build Signals
The companion KUnit file exercises missing properties, global values, name matching, default fallback, count mismatches, and unsupported values. Build signal is successful export resolution for the common-property helpers.
