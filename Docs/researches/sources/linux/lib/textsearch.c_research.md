# Research: sources/linux/lib/textsearch.c

## Purpose
This file implements the generic kernel textsearch core. It registers named search algorithms, creates algorithm-specific search configurations, provides a continuous-buffer search wrapper, and destroys configurations.

## Important APIs/Data Structures
The public APIs are `textsearch_register()`, `textsearch_unregister()`, `textsearch_prepare()`, `textsearch_find_continuous()`, and `textsearch_destroy()`. The file maintains a global RCU-protected `ts_ops` list guarded for updates by `ts_mod_lock`. `struct ts_linear_state` adapts a single contiguous buffer to the block-oriented `get_next_block()` callback contract.

## Control Flow
Algorithm modules call `textsearch_register()` with a unique name and required callbacks. Consumers call `textsearch_prepare()`, which rejects zero-length patterns, looks up an algorithm under RCU, optionally autoloads `ts_<algo>`, calls the algorithm `init()`, and stores the selected ops in the returned config. `textsearch_find_continuous()` installs `get_linear_data()` into the config and delegates to `textsearch_find()`. `textsearch_destroy()` invokes an optional algorithm destroy callback, drops the module reference, and frees the config.

## Dependencies
The file depends on module reference counting, RCU list traversal, spinlocks, `request_module()` when modules are enabled, slab allocation, and the `linux/textsearch.h` contract.

## Integration Points
It is the common dispatcher used by `ts_bm.c`, `ts_kmp.c`, and `ts_fsm.c`, and by any caller that wants algorithm-selectable text search. Algorithm modules integrate through `struct ts_ops`.

## Risks
Registration requires unique names and complete callback tables. Module reference handling must pair successful lookup/prepare with destroy. `textsearch_find_continuous()` mutates `conf->get_next_block`, so shared configurations must still use separate state and compatible caller assumptions.

## Test/Build Signals
Build success requires the textsearch header contract to match all algorithm modules. Runtime signals include successful algorithm registration, successful `textsearch_prepare()` for known algorithms, `-EINVAL` for empty patterns, and `UINT_MAX` from search paths when no match exists.
