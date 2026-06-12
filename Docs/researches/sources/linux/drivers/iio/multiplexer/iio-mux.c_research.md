# Research: sources/linux/drivers/iio/multiplexer/iio-mux.c

## Purpose
Implements a platform IIO driver that exposes multiple child IIO channels by selecting states on a hardware mux in front of one parent IIO channel.

## Important APIs/Data Structures
`struct mux` owns the mux control, parent IIO channel, synthesized channel array, copied ext-info descriptors, child caches, cached state, and settle delay. `struct mux_child` holds per-child ext-info cache entries. `mux_info` implements raw read, raw availability, and raw write routing.

## Control Flow
Probe obtains the `"parent"` IIO channel, reads the `channels` string-array property, counts non-empty child labels, allocates one private block for state plus children/channels/ext-info, obtains the mux control, configures each child channel, and registers the IIO device. Reads/writes call `iio_mux_select()`, which selects the mux state with optional delay and restores cached ext-info for the selected child before delegating to the parent channel; each operation then deselects.

## Dependencies
Uses IIO consumer/provider APIs, mux consumer APIs, device properties, platform driver core, devm allocation, and cleanup helpers.

## Integration Points
Matches OF compatible `"io-channel-mux"`. Parent channel capabilities and ext-info are mirrored into the child IIO device. The `settle-time-us` property controls post-select delay.

## Risks
Ext-info caching is subtle: writable/readable parent ext-info is cached per child and replayed when switching states. Failed writes clear cached state and deselect. The driver has no explicit mutex, so concurrency depends on underlying mux/IIO APIs and may need review for parallel sysfs access.

## Test/Build Signals
Build requires `CONFIG_MULTIPLEXER` through Kconfig selection. Runtime testing should verify channel labels, mux state selection, raw read/write passthrough, raw availability, ext-info persistence per mux state, and settle delay behavior.
