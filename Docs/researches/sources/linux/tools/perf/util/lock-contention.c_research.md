# Research: sources/linux/tools/perf/util/lock-contention.c

## Purpose
`lock-contention.c` implements common lock-contention aggregation helpers: parsing user call-stack filters, maintaining the global lock-stat hash table, and checking whether a recorded call stack matches requested lock caller filters.

## Important APIs/Data Structures
- `parse_call_stack()` parses a comma/space-separated filter string into `struct callstack_filter` entries.
- `needs_callstack()` reports whether any call-stack filters were configured.
- `lock_stat_find()` and `lock_stat_findnew()` locate or allocate `struct lock_stat` entries keyed by lock address.
- `match_callstack_filter()` resolves stack IPs to kernel symbols and searches for configured substrings.
- `lockhash_table` is the external hash table used by lock contention collectors.

## Control Flow
Filter parsing duplicates the option string, tokenizes it with `strtok_r()`, allocates one variable-length filter node per token, and appends each node to the `callstack_filters` list.

Lock-stat lookup hashes the lock address with `LOCKHASH_BITS`, walks the selected hlist, and matches exact `addr`. The find-or-create variant allocates a zeroed `lock_stat`, duplicates the lock name, initializes `wait_time_min` to `ULLONG_MAX`, and links the entry into the hash bucket.

Call-stack filtering returns true when no filters exist. Otherwise it walks the supplied stack up to `max_stack_depth`, resolves each IP with `machine__find_kernel_symbol()`, and returns true when any symbol name contains any configured filter string. There is a powerpc-specific allowance for zero entries in early stack positions.

## Dependencies
- Uses `debug.h`, `env.h`, `machine.h`, and `symbol.h` for diagnostics, architecture lookup, and symbol resolution.
- Uses Linux hash/list/hlist and zalloc helpers.
- Data structure definitions come from `lock-contention.h`.

## Integration Points
- Shared by perf lock contention reporting and optional BPF-backed collection declared in the header.
- Relies on `machine.c` kernel symbol resolution to turn raw stack addresses into names.
- Uses `perf_env__arch()` to adapt stack termination rules for powerpc callchains.

## Risks
- `lockhash_table` must be allocated and initialized by the caller before lookup helpers are used.
- Filter entries are appended globally and this file does not provide a cleanup function.
- `strstr()` matching is intentionally broad; short filter strings can match unrelated kernel symbols.
- Allocation failures in filter or stat creation are reported but leave partially configured global state intact.

## Test/Build Signals
- Option parsing tests should cover comma and whitespace tokenization.
- Lock-stat tests should verify duplicate addresses return the original stat and new stats initialize wait minimums.
- Filtering tests need kernel symbol fixtures or mocked machine maps, including the powerpc zero-address exception.
