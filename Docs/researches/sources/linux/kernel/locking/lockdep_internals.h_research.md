# Research: sources/linux/kernel/locking/lockdep_internals.h

## Purpose

`lockdep_internals.h` shares lockdep-private constants, bit encodings, statistics declarations, and helper prototypes between the core validator and proc/stat reporting code. It is not a public lock API; it defines the internal vocabulary that keeps `lockdep.c` and `lockdep_proc.c` in sync.

## Important APIs and data structures

- `enum lock_usage_bit` expands `lockdep_states.h` into write/read and used/enabled state bits, followed by `LOCK_USED`, `LOCK_USED_READ`, and `LOCK_USAGE_STATES`.
- `LOCKF_*` masks encode each usage bit as a bitmask and aggregate IRQ masks such as `LOCKF_ENABLED_IRQ_ALL`, `LOCKF_USED_IN_IRQ_ALL`, `LOCKF_IRQ`, and `LOCKF_IRQ_READ`.
- Sizing constants define `MAX_LOCKDEP_ENTRIES`, `MAX_LOCKDEP_CHAINS_BITS`, `MAX_LOCKDEP_CHAINS`, `MAX_STACK_TRACE_ENTRIES`, and `STACK_TRACE_HASH_SIZE`, with smaller values under `CONFIG_LOCKDEP_SMALL`.
- Chain context bits `LOCK_CHAIN_SOFTIRQ_CONTEXT` and `LOCK_CHAIN_HARDIRQ_CONTEXT` describe the IRQ context for cached lock chains.
- Proc-facing externs expose `lock_chains[]`, `lock_classes[]`, `lock_classes_in_use[]`, class/chain/stack counters, BFS depth, and chain hlock allocator counters.
- Helper prototypes include `get_usage_chars()`, `__get_key_name()`, `lock_chain_get_class()`, `lockdep_next_lockchain()`, `lock_chain_count()`, and dependency counting functions.
- Under `CONFIG_DEBUG_LOCKDEP`, `struct lockdep_stats` provides per-CPU counters for chain lookup hits/misses, IRQ trace events, redundant checks, BFS checks, and per-class operation counts.

## Control flow

The header itself has no runtime control flow. Its macro expansion pattern is important: each `LOCKDEP_STATE()` entry from `lockdep_states.h` becomes four usage bits and four `LOCKF_*` masks. The aggregate masks are then used by `lockdep.c` to mark and compare usage states and by `lockdep_proc.c` to summarize safe/unsafe class counts.

## Dependencies

It depends on lockdep public types and constants from included kernel headers before inclusion, especially `struct lock_class`, `struct lock_chain`, `struct lockdep_subclass_key`, `MAX_LOCKDEP_KEYS`, `MAX_LOCKDEP_KEYS_BITS`, `CONFIG_LOCKDEP_BITS`, and `XXX_LOCK_USAGE_STATES`. It includes `lockdep_states.h` multiple times through macro expansion.

## Integration points

`lockdep.c` defines the extern variables and implements the helper functions declared here. `lockdep_proc.c` consumes them to implement `/proc/lockdep`, `/proc/lockdep_chains`, `/proc/lockdep_stats`, and `/proc/lock_stat`. The `static_assert(LOCK_TRACE_STATES == LOCK_USAGE_STATES)` ties this internal bit layout to the public trace-state count.

## Risks

Adding a new state in `lockdep_states.h` requires the public usage-state counts to stay synchronized or the static assertion fails. Bit encodings assume paired read/write and used/enabled positions, so changing the order would break mask transforms in `lockdep.c`. Static allocation sizes are compile-time tradeoffs; too small disables lockdep during heavy workloads, while too large can exceed architecture memory limits noted for `CONFIG_LOCKDEP_SMALL`.

## Test/build signals

Compile-time signals are the most direct: macro expansion must produce valid enum values and the `LOCK_TRACE_STATES` assertion must pass. Runtime signals appear through `/proc/lockdep_stats`, especially class, dependency, chain, stack-trace, and debug counter fields whose declarations come from this header.
