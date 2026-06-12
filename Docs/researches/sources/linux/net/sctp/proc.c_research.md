# Research: sources/linux/net/sctp/proc.c

## Purpose

`proc.c` exposes SCTP protocol state through procfs. It creates per-network-namespace files for SNMP counters, endpoints, associations, and remote-address transport details.

## Important APIs/Data Structures

- `sctp_snmp_list[]` maps textual MIB names to SCTP MIB fields.
- `sctp_snmp_seq_show()` prints `/proc/net/sctp/snmp`.
- `sctp_seq_dump_local_addrs()` and `sctp_seq_dump_remote_addrs()` format local and peer addresses using address-family `seq_dump_addr()` hooks and mark primary addresses with `*`.
- Endpoint seq operations (`sctp_eps_ops`) iterate `sctp_ep_hashtable`.
- Transport seq operations use `struct sctp_ht_iter` and rhashtable iterators to walk transports for associations and remote-address views.
- `sctp_assocs_seq_show()` prints `/proc/net/sctp/assocs`.
- `sctp_remaddr_seq_show()` prints `/proc/net/sctp/remaddr`.
- `sctp_proc_init()` creates the `sctp` proc directory and entries.

## Control Flow

Per-net initialization calls `sctp_proc_init()`, which creates `/proc/net/sctp` and then `snmp`, `eps`, `assocs`, and `remaddr`. If any creation fails, it removes the subtree and reports `-ENOMEM`.

Reading `snmp` folds per-CPU SCTP MIB values into a local buffer and prints each configured counter. Reading `eps` iterates endpoint hash buckets and filters by network namespace. Reading `assocs` and `remaddr` walks the transport rhashtable; each transport points to its association, and the show function prints association-level or per-transport details.

## Dependencies

This file depends on procfs, seq-file APIs, SCTP hash tables from `input.c`, SCTP MIB storage initialized in `protocol.c`, address-family hooks registered by `protocol.c`/`ipv6.c`, and socket identity helpers.

## Integration Points

- Called from `sctp_defaults_init()` in `protocol.c`.
- Reads endpoint and transport tables populated by socket bind/listen/connect and association setup paths.
- Relies on `sctp_transport_get_idx()`, `sctp_transport_get_next()`, and transport reference handling around rhashtable walks.
- Complements object counters from `objcnt.c`.

## Risks

Proc iteration must hold or release locks/references correctly while walking endpoint hash buckets and transport rhashtables. Output includes kernel pointer fields formatted with `%pK`, so visibility depends on kernel pointer restrictions. Association and transport state can change while proc readers iterate, making RCU and reference correctness important.

## Test/Build Signals

Requires `CONFIG_PROC_FS` for proc entries. Runtime checks should verify `/proc/net/sctp/snmp`, `eps`, `assocs`, and `remaddr` appear per namespace, print headers, filter by namespace, and remain stable while SCTP sockets and associations are created/destroyed. SNMP counters should reflect traffic seen through `input.c`, `output.c`, and `outqueue.c`.
