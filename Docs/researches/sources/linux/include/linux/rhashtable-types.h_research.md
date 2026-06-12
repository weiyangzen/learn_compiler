# Research: sources/linux/include/linux/rhashtable-types.h

## Purpose
This header contains the lightweight public type definitions for Linux resizable hash tables that may be needed by other headers without pulling in the full inline implementation from `rhashtable.h`.

## Important APIs/data structures
It defines `struct rhash_head`, `struct rhlist_head`, `struct rhashtable_compare_arg`, hash and compare function typedefs, `struct rhashtable_params`, `struct rhashtable`, `struct rhltable`, `struct rhashtable_walker`, and `struct rhashtable_iter`. It declares `rhashtable_init_noprof`/`rhltable_init_noprof` and wraps them with allocation profiling hooks through `rhashtable_init` and `rhltable_init`.

## Control flow
There is no algorithmic implementation here. Users embed `rhash_head` or `rhlist_head` in objects, configure `rhashtable_params`, initialize a table, and then use the full rhashtable API elsewhere for lookup/insert/remove/walk operations.

## Dependencies
The header depends on allocation profiling tags, atomics, compiler annotations, IRQ work types, mutexes, and workqueue types. Some structures reference lists and spinlocks through included kernel type definitions.

## Integration points
It integrates data structures across networking, filesystems, security, and other subsystems that need scalable RCU-friendly hash tables while avoiding heavy inline dependencies in their own headers.

## Risks
Offsets in `rhashtable_params` must match the containing object layout. `key_len`, hash functions, and comparison functions must be consistent or lookups/removals fail. `rhlist` mode is distinct from normal unique-key mode and must be selected consistently.

## Test/build signals
Build signals include header users compiling with embedded hash heads and table fields. Runtime signals, through the full API, include successful initialization, lookup/insert/remove behavior, duplicate-list handling for `rhltable`, and iterator correctness.
