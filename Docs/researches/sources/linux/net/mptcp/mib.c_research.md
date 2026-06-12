# Research: sources/linux/net/mptcp/mib.c

## Purpose

`mib.c` maps MPTCP internal MIB counters to `/proc/net/netstat`-style names, allocates per-netns counter storage lazily, and emits aggregate MPTCP extended statistics.

## Important APIs/Data Structures

- `mptcp_snmp_list[]` maps human-readable counter names to `enum linux_mptcp_mib_field` values.
- `mptcp_mib_alloc()` allocates `struct mptcp_mib` per-CPU storage for a network namespace.
- `mptcp_seq_show()` emits the `MPTcpExt` header and values into a seq_file.

## Control Flow

`mptcp_mib_alloc()` allocates per-CPU MIB storage when the first MPTCP socket needs it and installs it with `cmpxchg()` so concurrent allocations leave only one active copy. `mptcp_seq_show()` prints all counter names, gathers per-CPU totals with `snmp_get_cpu_field_batch_cnt()` if storage exists, then prints the summed values in matching order.

## Dependencies

The file depends on `mib.h`, SNMP/per-CPU counter helpers, seq_file, network namespace MIB storage, and the MPTCP call sites that increment the enumerated counters.

## Integration Points

`mib.h` inline helpers update the counters from option parsing, path management, fallback, retransmission, and diagnostics paths. The proc/netstat machinery calls `mptcp_seq_show()` to expose values. MPTCP socket creation paths call `mptcp_mib_alloc()` before counters are used.

## Risks

The order of `mptcp_snmp_list[]` must remain consistent with enum values in `mib.h`; mismatches produce misleading statistics. Lazy allocation means early increments before allocation are intentionally skipped by the inline helpers. Concurrent allocation relies on `cmpxchg()` and correct freeing of losing allocations.

## Test/Build Signals

Build with MPTCP core. Runtime signals include `MPTcpExt` lines appearing in netstat/proc output, counters increasing for MP_CAPABLE, MP_JOIN, ADD_ADDR, RM_ADDR, fallback, reset, and stale-subflow scenarios, and no per-CPU allocation leaks under concurrent first-use.
