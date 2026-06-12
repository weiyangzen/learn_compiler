# Research: sources/linux/drivers/soundwire/generic_bandwidth_allocation.c

## Purpose
This file implements the generic SoundWire bandwidth allocation algorithm. It selects bus clock/frame parameters and computes master/slave transport and port parameters for PCM and BPT streams, including support for grouping by stream rate and lane.

## Important APIs and Data Structures
- `struct sdw_group_params` tracks rate, lane, available frame bandwidth, payload bandwidth, and horizontal width for one group.
- `struct sdw_group` stores dynamically sized arrays of unique stream rates and lanes.
- `sdw_compute_slave_ports()` is exported for master drivers that compute master-side placement themselves.
- `sdw_compute_params()` is the exported generic bus `compute_params` callback.

## Control Flow
For normal streams, `sdw_compute_params()` first calls `sdw_compute_bus_params()` to select current data rate and frame shape. It then calls `sdw_compute_port_params()` to group active streams by rate/lane, calculate each group's required horizontal frame width, and fill master and slave transport/port parameters.

`sdw_compute_bus_params()` chooses candidate clock values from clock gears, explicit clock frequencies, or the maximum data rate. It limits dynamic scaling if any participating slave lacks support. If lane 0 cannot satisfy bandwidth, it tries to place streams on connected nonzero lanes, updating lane bandwidth usage and per-port lane fields. It then computes the default column count from data rate, frame rate, and row count and validates the frame shape.

For BPT streams, `sdw_compute_params()` uses DP0-specific helpers that assign transport and port parameters with full available column width and normal data mode.

`sdw_compute_slave_ports()` fills slave-port parameters from a master transport placement and handles TX mirror mode by resetting the port block offset when slave channels mirror the full stream.

## Dependencies
The file depends on SoundWire core runtime structures from `bus.h`, public SoundWire stream states and parameter types, Linux bit operations, and dynamic allocation helpers.

## Integration Points
- Selected by AMD and Intel Kconfig options and exposed as `sdw_compute_params`.
- Master drivers install this function into `bus->compute_params` unless they provide their own allocator.
- Cadence and AMD code consume the resulting port and transport parameters through their `port_ops`.
- `sdw_compute_slave_ports()` is directly used by AMD manager-specific allocation.

## Risks
- `sdw_add_element_group_count()` can leak the old `group->rates` allocation if `krealloc(group->lanes)` fails after rates has already grown.
- The first runtime and first slave runtime influence multi-lane selection; unusual topologies may need more exhaustive search.
- The allocator assumes default row/frame-rate properties are valid and returns `-EINVAL` if they are missing.
- `bus->lane_used_bandwidth` is updated during lane selection; callers must ensure it is initialized/reset appropriately before recomputation.
- Frame-width calculations can reject valid-looking stream sets if control-column or lane constraints are exceeded.

## Test and Build Signals
- Build requires `CONFIG_SOUNDWIRE_GENERIC_ALLOCATION`.
- Tests should cover single-rate streams, multiple-rate grouping, lane 0 saturation, multi-lane mapping, slaves without clock scaling support, BPT DP0 streams, and invalid default frame settings.
- Regression tests should include stream states `CONFIGURED`, `PREPARED`, `ENABLED`, `DISABLED`, and `DEPREPARED` because state filtering affects bandwidth accounting.
