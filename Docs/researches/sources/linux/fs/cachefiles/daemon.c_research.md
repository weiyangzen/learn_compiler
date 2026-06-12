# Research: sources/linux/fs/cachefiles/daemon.c

## Purpose
`daemon.c` implements the `/dev/cachefiles` userspace control interface. It allows a privileged cachefiles daemon to configure a cache, bind and unbind it, monitor culling state, issue cull/in-use commands, set thresholds, and, when enabled, dispatch on-demand commands.

## Important APIs and Data Structures
The exported object is `cachefiles_daemon_fops`, with `.open`, `.release`, `.read`, `.write`, `.poll`, and `.llseek`. `struct cachefiles_daemon_cmd` maps command strings to handlers. The file initializes `struct cachefiles_cache` state, including daemon mutex, waitqueue, volume/object lists, request xarrays, threshold percentages, and unbind pin count.

Important helpers include `cachefiles_flush_reqs()`, `cachefiles_get_unbind_pincount()`, and `cachefiles_put_unbind_pincount()`.

## Control Flow
`cachefiles_daemon_open()` requires `CAP_SYS_ADMIN`, enforces a single open with `cachefiles_open`, allocates the cache object, initializes synchronization and defaults, and stores it in `file->private_data`.

`cachefiles_daemon_write()` copies and parses one command, serializes execution with `daemon_mutex`, rejects dead caches, then dispatches to handlers for `dir`, `tag`, `secctx`, percentage thresholds, `bind`, `cull`, `inuse`, `debug`, and optional `copen`/`restore`.

`cachefiles_daemon_read()` reports culling/free-space state for normal mode, or delegates to `cachefiles_ondemand_daemon_read()` in on-demand mode. `poll()` signals readable state changes or on-demand requests and uses `EPOLLOUT` to indicate active culling. `release()` marks the cache dead, flushes on-demand requests when needed, drops the daemon file, and decrements the unbind pin.

## Dependencies
The file depends on miscdevice registration in `main.c`, cache lifecycle in `cache.c`, path operations in `namei.c`, security context conversion, FS credential state, xarray request storage, and optional on-demand support.

## Integration Points
Userspace cachefilesd speaks this text protocol. `bind` is the integration point into FS-Cache registration. `cull` and `inuse` integrate with VFS current working directory handling and `namei.c`. On-demand mode integrates daemon reads, `copen`, `restore`, and request flushing with `ondemand.c`.

## Risks
The single-open global must be released on all teardown paths. Command parsing rejects embedded NULs and oversized writes, but handler behavior depends on careful state checks. On-demand request flushing has memory-barrier comments because daemon death races with request enqueueing. Threshold handlers must preserve `stop < cull < run < 100`.

## Test and Build Signals
Runtime signals include `/dev/cachefiles` open restrictions, correct parsing of cachefilesd configuration commands, bind failure messages for invalid directories or thresholds, poll wakeups when culling changes, and clean release. On-demand builds should accept `bind ondemand`, `copen`, and `restore`; non-on-demand builds should reject unexpected bind arguments.
