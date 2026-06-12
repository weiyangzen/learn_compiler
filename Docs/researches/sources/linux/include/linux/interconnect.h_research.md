# Research: sources/linux/include/linux/interconnect.h

## Purpose
Defines the consumer-side interconnect API for requesting bandwidth and enabling/disabling paths between hardware blocks.

## Important APIs/Data Structures
Unit conversion macros convert B/s, kB/s, MB/s, bit/s, and related units into framework units. `struct icc_bulk_data` supports bulk path operations. APIs get paths by name/index, set bandwidth, set tags, enable/disable, put, and perform bulk get/set/enable/disable with stubs when interconnect is disabled.

Structures: `struct icc_path`, `struct device`, `struct icc_bulk_data`.
Representative macros/constants: `Bps_to_icc`, `kBps_to_icc`, `MBps_to_icc`, `GBps_to_icc`, `bps_to_icc`, `kbps_to_icc`, `Mbps_to_icc`, `Gbps_to_icc`, `ICC_ALLOC_DYN_ID`.
Representative prototypes/inlines: `int devm_of_icc_bulk_get(struct device *dev, int num_paths, struct icc_bulk_data *paths);`; `void icc_put(struct icc_path *path);`; `int icc_enable(struct icc_path *path);`; `int icc_disable(struct icc_path *path);`; `int icc_set_bw(struct icc_path *path, u32 avg_bw, u32 peak_bw);`; `void icc_set_tag(struct icc_path *path, u32 tag);`; `const char *icc_get_name(struct icc_path *path);`; `void icc_bulk_put(int num_paths, struct icc_bulk_data *paths);`; `int icc_bulk_set_bw(int num_paths, const struct icc_bulk_data *paths);`; `int icc_bulk_enable(int num_paths, const struct icc_bulk_data *paths);`.

## Control Flow
Consumer drivers acquire one or more paths, vote average/peak bandwidth, enable during active use, lower or disable votes when idle, and release paths at teardown.

## Dependencies
- Direct includes: `linux/mutex.h`, `linux/types.h`.
- Configuration gates observed: `CONFIG_INTERCONNECT`.

## Integration Points
Used by device drivers to communicate QoS/bandwidth needs to providers defined through `interconnect-provider.h` and firmware graphs.

## Risks
Disabled configs make most calls no-op success or return `NULL`, so code must be written to tolerate absent interconnect control. Unit conversion mistakes directly affect power/performance.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For interconnect headers, useful runtime signals are provider registration, path lookup, and bandwidth vote propagation under both enabled and disabled `CONFIG_INTERCONNECT` builds.
