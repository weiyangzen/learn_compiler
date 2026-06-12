# Research: sources/linux/drivers/hwtracing/coresight/coresight-sysfs.c

## Purpose
Implements CoreSight sysfs control and topology link presentation. It provides source/sink enable attributes, simple management-register readers, device type groups, and bidirectional `/connections` symlinks.

## Important APIs/data structures
Exports `coresight_simple_show32()`, `coresight_simple_show_pair()`, `coresight_enable_sysfs()`, `coresight_disable_sysfs()`, `coresight_dev_type[]`, `coresight_create_conns_sysfs_group()`, `coresight_add_sysfs_link()`, `coresight_remove_sysfs_link()`, `coresight_make_links()`, and `coresight_remove_links()`. It uses a per-CPU `tracer_path` for processor sources and an `IDR` keyed by device-name hash for non-CPU sources.

## Control flow
Writing `enable_sink` marks a sink as selected for sysfs use. Writing `enable_source` validates the source, finds an activated downstream sink, builds and trace-ID-assigns a path, enables the path, enables the source, and stores the path for later cleanup. Disable reverses source, path, and reference state. Link creation builds `out:<port>` and `in:<port>` symlinks under each device's `connections` group.

## Dependencies
Depends on CoreSight core path helpers, trace ID helpers, Linux sysfs/device APIs, IDR, runtime PM, firmware labels, and private declarations from `coresight-priv.h`.

## Integration points
CoreSight device registration uses `coresight_dev_type[]` to attach source/sink/link/helper attribute groups. Component drivers use the simple register macros declared in `coresight-priv.h`, whose show callbacks live here. Topology resolution uses `coresight_make_links()` after connections resolve.

## Risks
Sysfs mode allows one path per CPU tracer and name-hash keyed paths for non-CPU sources; hash collisions or stale path bookkeeping would break disable. Source enable races with perf are handled through mode checks and `coresight_mutex`, but source drivers still manage their own mode transitions. `enable_sink` is only a boolean marker and does not validate reachability until source enable.

## Test/build signals
Runtime signals include visible `enable_sink`, `enable_source`, optional `label`, and `connections/nr_links` files; successful sysfs trace path enable/disable; and correct bidirectional connection symlinks.
