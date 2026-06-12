# Research: sources/linux/include/net/kcm.h

## Purpose
This header defines Kernel Connection Multiplexor internal state. KCM multiplexes message-oriented client sockets over attached lower sockets using strparser and optional BPF parsing, with per-mux/per-psock statistics and proc visibility.

## Important APIs and Data Structures
`struct kcm_sock` embeds a client `struct sock` and tracks mux membership, completion work, stats, selected TX/RX psocks, TX work, wait lists, sequence skb, TX mutex, and RX wait/disable state. `struct kcm_psock` represents an attached lower socket with saved socket callbacks, strparser state, mux pointer, ready/available lists, BPF parser, current RX/TX KCM owners, ready message skb, and saved stats. `struct kcm_mux` owns KCM sockets, attached psocks, aggregate stats, RX waiters/ready list/hold queue, and TX available/waiter lists protected by separate locks. `struct kcm_net` is the per-net mux list and aggregate counters.

`struct kcm_tx_msg` tracks partial transmit progress across fragments. `aggregate_psock_stats()` and `aggregate_mux_stats()` fold retiring object counters into aggregate storage. `kcm_proc_init()` and `kcm_proc_exit()` are available with procfs.

## Control Flow
Client KCM sockets enqueue messages for transmit and wait for an available psock when none is currently assigned. Attached psocks parse lower-socket streams via strparser/BPF, become ready when a complete message is available, and wake KCM RX waiters. During unattach or mux teardown, live psock/mux counters are aggregated so proc/stat consumers retain historical totals.

## Dependencies
The header depends on sk_buffs, core socket structures, strparser, KCM UAPI definitions, workqueues, mutexes/spinlocks, BPF programs, procfs conditionals, and per-net generic ID `kcm_net_id`.

## Integration Points
KCM socket implementation, psock attach/unattach code, strparser callbacks, BPF message parsers, proc reporting, and network namespace cleanup use these structures. Lower TCP sockets integrate through saved and replaced `state_change`, `data_ready`, and `write_space` callbacks.

## Risks
TX and RX state are protected by different locks and some booleans are intentionally not bitfields because different locks update them. Saved lower-socket callbacks must be restored exactly during unattach. Aggregation comments mention psock stats in both helpers, but `aggregate_mux_stats()` aggregates mux counters; mistakes here would skew proc stats. BPF parser lifetime must outlive psock parsing.

## Test and Build Signals
Signals include KCM socket creation, psock attach/unattach, BPF parser operation, strparser message boundaries, RX waiter wakeups, TX psock reservation/retry behavior, proc stats with `CONFIG_PROC_FS`, namespace teardown, and callback restoration on lower sockets.
