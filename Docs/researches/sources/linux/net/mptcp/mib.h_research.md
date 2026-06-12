# Research: sources/linux/net/mptcp/mib.h

## Purpose

`mib.h` defines the MPTCP extended statistics enum, per-CPU counter container, and inline update helpers used throughout the MPTCP implementation.

## Important APIs/Data Structures

- `enum linux_mptcp_mib_field` lists all MPTCP statistics fields, from MP_CAPABLE handshake counters through path-management, fallback, reset, window, and stale-subflow counters.
- `LINUX_MIB_MPTCP_MAX` aliases the enum maximum for array sizing.
- `struct mptcp_mib` stores an array of unsigned long counters.
- `MPTCP_ADD_STATS()`, `MPTCP_INC_STATS()`, `__MPTCP_INC_STATS()`, and `MPTCP_DEC_STATS()` wrap SNMP counter updates when per-net storage exists.
- `mptcp_mib_alloc()` is declared for lazy allocation.

## Control Flow

Call sites pass a `struct net *` and enum field to the inline helpers. Each helper first checks `net->mib.mptcp_statistics`; if storage is present it delegates to the corresponding SNMP macro. If storage is not allocated, the update is skipped.

## Dependencies

The header depends on `net/inet_common.h` and SNMP macro availability through included networking headers at call sites. It also depends on `mib.c` keeping name mappings aligned with the enum.

## Integration Points

The counters are used by `options.c`, `pm.c`, `pm_kernel.c`, `ctrl.c`, and other MPTCP files to track protocol behavior. `mib.c` allocates and exports the values. User space observes these counters through proc/netstat-style interfaces.

## Risks

Adding, removing, or reordering enum fields requires matching updates to `mptcp_snmp_list[]`. The helpers silently do nothing before MIB allocation, so allocation timing affects whether very early events are counted. `__MPTCP_INC_STATS()` must only be used in contexts suitable for the underlying unlocked SNMP update.

## Test/Build Signals

Build signals include no enum/name mismatch warnings from review or tests. Runtime signals include stable `MPTcpExt` output with all enum fields represented and expected increments for specific protocol actions such as MP_JOIN failures, ADD_ADDR drops, MP_FASTCLOSE, MP_RST, and window-sharing events.
