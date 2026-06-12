# Research: sources/linux/drivers/hwtracing/coresight/coresight-cfg-preload.c

## Purpose
This file wires statically compiled CoreSight configuration descriptors into syscfg initialization. It groups preloaded ETMv4 features and configurations and exposes `cscfg_preload()` to load them under a preload owner.

## Important APIs and Data Structures
- `preload_feats` lists feature descriptors such as `strobe_etm4x` and `gen_etrig_etm4x` when ETMv4 support is enabled.
- `preload_cfgs` lists configuration descriptors such as `afdo_etm4x` and `pstop_etm4x`.
- `preload_owner` marks ownership as `CSCFG_OWNER_PRELOAD`.
- `cscfg_preload(void *owner_handle)` assigns the owner handle and calls `cscfg_load_config_sets()`.

## Control Flow
During syscfg initialization, callers invoke `cscfg_preload()` with an owner handle. The function annotates the static preload owner and hands the null-terminated feature/config arrays to the syscfg loader. If ETMv4 source support is not built, the arrays contain only `NULL` sentinels.

## Dependencies
This file depends on `coresight-cfg-preload.h` for extern declarations, `coresight-config.h` for descriptor types, and `coresight-syscfg.h` for load-owner metadata and `cscfg_load_config_sets()`.

## Integration Points
It is the bridge between descriptor-only files (`coresight-cfg-afdo.c`, `coresight-cfg-pstop.c`) and the runtime syscfg subsystem. The owner metadata lets syscfg track that these definitions are static preloads rather than dynamically loaded configfs content.

## Risks
The arrays must stay null-terminated because loader iteration depends on it. Missing extern declarations or Kconfig guards can produce unresolved symbols or empty preload behavior. Because `preload_owner` is static mutable state, repeated preload calls overwrite `owner_handle`.

## Test and Build Signals
Build with and without `CONFIG_CORESIGHT_SOURCE_ETM4X` should validate the guarded arrays. Runtime signals include syscfg initialization returning success and the expected preloaded feature/config names appearing in CoreSight configuration interfaces.
