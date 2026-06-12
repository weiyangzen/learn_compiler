# Research: sources/linux/scripts/gdb/linux/slab.py

## Purpose
`slab.py` implements GDB diagnostics for SLUB caches, especially `lx-slabtrace` for allocation/free trace aggregation and `lx-slabinfo` for cache inventory.

## Important APIs/Data Structures
When `CONFIG_SLUB_DEBUG` is enabled, it caches `struct slab`, `struct kmem_cache`, `freeptr_t`, and `struct track`. Helpers decode slab flags, object layout, original allocation size, hardening-encoded freelist pointers, per-object track records, and per-location aggregate statistics.

## Control Flow
`lx-slabtrace --cache_name <name> --alloc|--free` finds a target cache, iterates per-node partial and full slab lists, marks free objects by walking the freelist, visits allocated objects, reads their allocation/free `track`, and aggregates by address, stack handle, and waste. `lx-slabinfo` iterates all slab caches and prints active objects, total objects, size, objects per slab, and pages per slab.

## Dependencies
The file depends on `linux.lists`, `linux.utils`, `linux.stackdepot`, `linux.constants`, and `linux.mm`. It also reads globals such as `slab_caches`, `nr_node_ids`, `jiffies_64`, and `__num_online_cpus`.

## Integration Points
It reuses `mm.page_ops()` for slab virtual addresses and KASAN tag handling, and `stackdepot.stack_depot_print()` for stack handles.

## Risks
All major functionality is gated by `CONFIG_SLUB_DEBUG`; stack printing further depends on `CONFIG_STACKDEPOT`. Hardened freelist decoding must match kernel encoding. Cache-name misses are not explicitly handled before indexing `target_cache`.

## Test/Build Signals
Run `lx-slabinfo` and selected `lx-slabtrace` commands on a debug kernel with SLUB debug enabled. Compare totals with `/proc/slabinfo` and confirm trace stacks appear for caches with `SLAB_STORE_USER`.
