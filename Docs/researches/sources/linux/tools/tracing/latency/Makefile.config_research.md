# Research: sources/linux/tools/tracing/latency/Makefile.config

## Purpose
This configuration fragment enforces `latency-collector` build dependencies and populates compiler/linker flags for libtraceevent and libtracefs.

## Important APIs/Data Structures
Key variables are `STOP_ERROR`, `LIB_INCLUDES`, `LDFLAGS`, `EXTLIBS`, `PKG_CONFIG`, `feature-libtraceevent`, and `feature-libtracefs`. The `lib_setup` make macro appends pkg-config cflags, library search paths, and library names for a requested library suffix.

## Control Flow
Unless `NO_LIBTRACEEVENT` disables the pkg-config check path, it first requires `pkg-config` to exist. It calls `feature_check` for `libtraceevent` and `libtracefs`. Each successful check records a detected config and calls `lib_setup`; each failure sets `STOP_ERROR` and prints package guidance. At the end, `STOP_ERROR=1` terminates the build.

## Dependencies
This file depends on `$(srctree)/tools/scripts/utilities.mak` and the feature-probing variables/functions supplied by `tools/build/Makefile.feature`. It expects pkg-config names `libtraceevent` and `libtracefs`.

## Integration Points
It is included by `sources/linux/tools/tracing/latency/Makefile` during configured build targets. The resulting `LIB_INCLUDES`, `LDFLAGS`, and `EXTLIBS` feed compilation and final linking of `latency-collector`.

## Risks
The conditional `ifndef ($(NO_LIBTRACEEVENT),1)` is unusual make syntax and should be treated carefully; if modified incorrectly it can break dependency gating. Library flags are collected with shelling out to pkg-config, so cross-builds need the correct `PKG_CONFIG` environment.

## Test/Build Signals
Expected success emits detected `CONFIG_LIBTRACEEVENT` and `CONFIG_LIBTRACEFS` feature state and lets the parent Makefile continue. Expected failure prints missing development package hints and exits with `Please, check the errors above.`
