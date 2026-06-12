# Research: sources/linux/net/llc/llc_proc.c

## Purpose
`llc_proc.c` exposes LLC socket and connection state through `/proc/net/llc/socket` and `/proc/net/llc/core`. It implements seq_file iteration over all SAP socket hash buckets and formats user-visible summaries of LLC addresses, queues, states, timers, and flags.

## Important APIs/data structures
- `llc_seq_socket_ops` and `llc_seq_core_ops` provide seq_file iteration and display callbacks.
- `llc_get_sk_idx()`, `llc_seq_start()`, `llc_seq_next()`, and `llc_seq_stop()` iterate `llc_sap_list` and per-SAP `sk_laddr_hash` buckets under RCU plus `sap->sk_lock`.
- `llc_seq_socket_show()` prints socket type, local/remote MAC/SAP, queues, socket state, uid, and link.
- `llc_seq_core_show()` prints connection state name, retry/window counters, flags, timer-pending bits, backlog status, and user ownership.
- `llc_proc_init()` and `llc_proc_exit()` create and remove the proc directory and files.

## Control flow
Opening a proc file starts a seq iteration under `rcu_read_lock_bh()`. Position zero emits a header; later positions locate the matching socket by walking SAPs and local-address buckets. Iteration keeps the current SAP lock while returning a socket, advances within a bucket, then moves across buckets and SAPs, unlocking the previous SAP as needed. Show callbacks format either socket-level or core connection-level fields from the same iterator.

## Dependencies
The file depends on procfs, seq_file, kernel UID formatting, network namespace proc roots, `llc_sap_list`, LLC connection state constants, timers, socket queue accounting, and `struct llc_sock` fields from the connection layer.

## Integration points
`llc_conn.c` owns the socket fields displayed here. `llc_core.c` owns the global SAP list. `llc_sap_add_socket()` and `llc_sap_remove_socket()` maintain the hash buckets traversed by proc. The init/exit hooks are expected to be called by the LLC module setup outside this file.

## Risks
The iterator combines RCU traversal with per-SAP spinlocks; incorrect lock handoff can deadlock or expose freed sockets. Display indexes `llc_conn_state_names[llc->state]`, so invalid state values can read outside the intended names. Queue and timer fields are snapshots and may race with live connection changes. Proc setup has partial-failure cleanup that must remain consistent with file creation order.

## Test/build signals
Build signals include procfs and seq operations compiling with current kernel APIs. Runtime signals should cover proc file creation/removal, empty output, multiple SAPs and buckets, concurrent socket add/remove while reading, correct formatting for stream and datagram sockets, timer-pending display, and cleanup after partial init failure.
