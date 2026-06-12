# Research: sources/linux/fs/cachefiles/Kconfig

## Purpose
This Kconfig file declares the build-time configuration switches for the CacheFiles backend. CacheFiles lets FS-Cache use a mounted local filesystem as persistent cache storage for network filesystems and other netfs users.

## Important APIs and Data Structures
The file defines four config symbols rather than C APIs. `CACHEFILES` is the main tristate feature. `CACHEFILES_DEBUG` enables dynamic debug mask handling in the module. `CACHEFILES_ERROR_INJECTION` enables a sysctl-backed fault injection path. `CACHEFILES_ONDEMAND` enables userspace-assisted on-demand reads.

## Control Flow
The configuration flow starts with `CACHEFILES`, which depends on `NETFS_SUPPORT`, `FSCACHE`, and `BLOCK`. Optional features are selectable only after `CACHEFILES` is enabled. Error injection additionally depends on `SYSCTL`. On-demand mode defaults to disabled and must be explicitly enabled.

## Dependencies
The main dependency chain ties CacheFiles to netfs library support, FS-Cache cookies and cache operations, and block-backed storage. The sysctl dependency is required for runtime error injection controls. On-demand mode depends only on the base CacheFiles feature and is compiled into the module when selected.

## Integration Points
This file controls which objects from `fs/cachefiles/Makefile` are compiled. `CACHEFILES_ERROR_INJECTION` adds `error_inject.o`, and `CACHEFILES_ONDEMAND` adds `ondemand.o`. It also controls conditional code in `internal.h`, `daemon.c`, and `io.c`.

## Risks
Misconfiguration can silently remove runtime behaviors: on-demand daemon commands and anonymous fd handling are not present without `CACHEFILES_ONDEMAND`, and test fault paths are not present without `CACHEFILES_ERROR_INJECTION`. The main option is a tristate, so consumers must handle built-in versus module combinations with FS-Cache and netfs.

## Test and Build Signals
Build signals are successful compilation with `CACHEFILES=m` and `CACHEFILES=y`, plus matrix coverage for debug, error injection, and on-demand combinations. Runtime signals are registration of `/dev/cachefiles` from the main module and, when enabled, sysctl availability for error injection and daemon support for `bind ondemand`, `copen`, and `restore`.
