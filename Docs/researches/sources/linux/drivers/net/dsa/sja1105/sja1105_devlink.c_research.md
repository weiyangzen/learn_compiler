# Research: sources/linux/drivers/net/dsa/sja1105/sja1105_devlink.c

## Purpose
This file implements SJA1105 devlink integration. It exposes fixed ASIC identification and creates a devlink region that snapshots the current packed static configuration for diagnostics.

## Important APIs/Data Structures
`sja1105_region_static_config_ops` defines the `static-config` devlink region with a snapshot callback and `kfree` destructor. `enum sja1105_region_id` currently has one region, and `struct sja1105_region` pairs region ops with a size callback. Public entry points are `sja1105_devlink_info_get()`, `sja1105_devlink_setup()`, and `sja1105_devlink_teardown()`.

## Control Flow
During devlink setup, `sja1105_setup_devlink_regions()` allocates an array of region pointers, computes each region size, creates the DSA devlink region, and records it for teardown. Static-config snapshotting computes the current static config length and a maximum possible length, allocates a zeroed buffer of the maximum size, then asks `static_config_buf_prepare_for_upload()` to pack the current config into the buffer. Teardown destroys each registered region and frees the pointer array.

## Dependencies
The file depends on `sja1105.h`, DSA devlink helpers (`dsa_devlink_to_ds()`, `dsa_devlink_region_create()`, `dsa_devlink_region_destroy()`), devlink info APIs, SJA1105 static config initialization and length helpers, and SPI/static-config upload preparation code.

## Integration Points
The SJA1105 main driver calls `sja1105_devlink_setup()` and `sja1105_devlink_teardown()` as part of switch lifecycle and wires `sja1105_devlink_info_get()` into DSA/devlink info handling. The region snapshot is a diagnostic integration point for userspace devlink tooling to inspect what static config the driver is applying.

## Risks
The maximum static config size is computed dynamically by initializing a dummy config and setting every implemented table to max entries; if static table ops are incomplete or fail to initialize, the region size can become zero. Snapshot allocation uses the max length but packs only the current length; callers must interpret unused trailing bytes correctly. Region setup teardown assumes `priv->regions` is valid after successful setup. Any static config packing bug is exposed directly to devlink snapshots.

## Test/Build Signals
Build should resolve DSA devlink helpers and static config functions. Runtime validation includes `devlink info` showing the ASIC ID string from `priv->info->name`, successful creation of the `static-config` region, snapshot capture without allocation or packing errors, and clean teardown during driver removal.
