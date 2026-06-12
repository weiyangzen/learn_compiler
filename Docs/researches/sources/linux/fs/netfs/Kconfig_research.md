# Research: sources/linux/fs/netfs/Kconfig

## Purpose

This Kconfig file defines the build-time options for the generic network filesystem helper library and FS-Cache support. It gates the netfs helper code, optional runtime statistics, dynamic debugging, and the generic filesystem local caching manager used by network and other filesystems.

## Important APIs/Data Structures

- `config NETFS_SUPPORT` is a tristate base symbol enabling the netfs helper library for buffered I/O, read segmentation, local caching integration, and transparent huge page support.
- `config NETFS_STATS` enables netfs/local-cache statistics when `NETFS_SUPPORT` and `PROC_FS` are available.
- `config NETFS_DEBUG` enables dynamic debug control through the netfs module debug parameter.
- `config FSCACHE` enables the generic local caching manager and depends on `NETFS_SUPPORT`.
- `config FSCACHE_STATS` enables FS-Cache statistics, depends on `FSCACHE` and `PROC_FS`, and selects `NETFS_STATS`.

## Control Flow

There is no runtime control flow in this file. Its configuration flow is dependency-driven: selecting or enabling `NETFS_SUPPORT` makes the netfs object build possible; enabling `FSCACHE` adds the FS-Cache cache manager layer; enabling the stats symbols includes procfs-facing statistics support. `FSCACHE_STATS` automatically selects `NETFS_STATS` so the shared statistics infrastructure is present.

## Dependencies

`NETFS_STATS` and `FSCACHE_STATS` depend on `PROC_FS` because the statistics are exported under `/proc/fs/fscache/stats`. `FSCACHE` depends on `NETFS_SUPPORT`, and `NETFS_DEBUG` also depends on `NETFS_SUPPORT`. The help text points users to the filesystem caching documentation for the FS-Cache backend model.

## Integration Points

The symbols in this file are consumed by `sources/linux/fs/netfs/Makefile` to include the netfs core objects, stats objects, FS-Cache objects, proc objects, and cache stats objects. Network filesystem clients such as AFS, Ceph, 9P, and similar code can depend on `NETFS_SUPPORT`/`FSCACHE` to use the helper APIs implemented in the netfs directory.

## Risks

Statistics add overhead because many counters may bounce across CPU cachelines on multi-CPU systems. Misconfiguring `FSCACHE_STATS` without the selected netfs stats support would break shared counter references, which is why the `select NETFS_STATS` line matters. If `NETFS_SUPPORT` is disabled, filesystems expecting these helper APIs must not build against them.

## Test/Build Signals

Build signals are Kconfig resolution and object inclusion under combinations of `NETFS_SUPPORT=m/y`, `FSCACHE=y`, `PROC_FS=y/n`, and stats/debug enabled. Runtime signals include `/proc/fs/fscache/stats` appearing only for stats-capable procfs builds and dynamic debug parameters being present only when `NETFS_DEBUG` is enabled.
