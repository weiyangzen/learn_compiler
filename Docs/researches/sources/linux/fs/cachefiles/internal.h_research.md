# Research: sources/linux/fs/cachefiles/internal.h

## Purpose
`internal.h` is the private interface for the CacheFiles implementation. It defines shared structures, flags, inline helpers, cross-file prototypes, optional feature stubs, error macros, and debug/assertion macros used by the CacheFiles source files.

## Important APIs and Data Structures
Core structures are `struct cachefiles_cache`, `struct cachefiles_volume`, `struct cachefiles_object`, `struct cachefiles_req`, and, under on-demand mode, `struct cachefiles_ondemand_info`. Important enums include `cachefiles_content`, `cachefiles_object_state`, and `cachefiles_has_space_for`.

The cache object tracks FS-Cache registration, mount, store and graveyard dentries, active volume/object lists, daemon state, threshold values, culling state, on-demand request xarrays, security ID, and credential override. Objects track cookies, backing files, cooked names, content state, tmpfile state, and optional on-demand state.

Inline helpers include cache resource accessors, on-demand mode checks, request state helpers, security override wrappers, and fault-injection wrappers.

## Control Flow
This header does not drive execution directly. Instead, it defines the shared contracts used by each implementation file. Cache lifecycle flows from daemon setup to `cachefiles_add_cache()`, object lifecycle flows through FS-Cache callbacks, I/O flows through netfs cache ops, and on-demand request flow uses the xarray and state helpers defined here.

## Dependencies
The header depends on FS-Cache cache interfaces, credentials, Linux Security Module APIs, xarray, public cachefiles UAPI structures, and trace events. It conditionally depends on `CONFIG_CACHEFILES_ONDEMAND` and `CONFIG_CACHEFILES_ERROR_INJECTION`.

## Integration Points
All CacheFiles C files include this header. It is the binding point between build-time feature switches and runtime code: disabled features expose stubs, while enabled features expose real declarations. It also declares `cachefiles_cache_ops`, `cachefiles_daemon_fops`, `cachefiles_object_jar`, and the functions implemented across the subsystem.

## Risks
Structure layout and flag definitions are shared across many files, so semantic changes have broad impact. The on-demand stubs must match real function behavior enough for non-on-demand builds. The `cachefiles_io_error()` macro marks the cache dead and may flush requests, so callers must understand that some errors change global cache state.

## Test and Build Signals
Build signals include successful compilation with on-demand and error injection both enabled and disabled. Runtime signals are coherent trace output, correct object reference traces, expected debug mask behavior when `CACHEFILES_DEBUG` is set, and no unresolved symbols from conditional prototypes.
