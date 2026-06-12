# Research: sources/linux/include/net/sock_reuseport.h

## Purpose
Declares the SO_REUSEPORT group container and helper API used to share incoming flows across compatible sockets, optionally under BPF selection and migration control.

## Important APIs/data structures
The central structure is `struct sock_reuseport`, which stores an RCU head, socket counters, bind-in-any marker, incoming CPU, BPF program pointer, overflow timestamp, and a flexible array of socket pointers. Public APIs include `reuseport_alloc()`, `reuseport_add_sock()`, `reuseport_detach_sock()`, `reuseport_stop_listen_sock()`, `reuseport_select_sock()`, `reuseport_migrate_sock()`, `reuseport_attach_prog()`, `reuseport_detach_prog()`, `reuseport_has_conns()`, `reuseport_has_conns_set()`, and `reuseport_update_incoming_cpu()`.

## Control flow
A socket allocates or joins a reuseport group, then packet lookup calls `reuseport_select_sock()` with a hash and optional skb to pick the target socket. BPF programs can override or guide selection. Detach and stop-listen paths remove sockets while preserving RCU safety. Connection state and incoming CPU metadata let listeners migrate or steer load.

## Dependencies
Depends on `struct sock`, `struct sk_buff`, spinlocks, RCU lifetime, and optional BPF programs through `struct bpf_prog`.

## Integration points
Used by UDP and TCP listener lookup, syncookie overflow tracking in TCP, BPF reuseport programs, socket bind/listen teardown, and receive-side flow distribution.

## Risks
Group arrays are RCU-visible and flexible-sized, so counter updates and detach ordering must match lifetime rules. Selection must handle sockets stopping listen or migrating without returning a freed socket. BPF attachment adds validation and reference ownership risks.

## Test/build signals
Build coverage comes from SO_REUSEPORT-enabled protocols. Runtime signals are balanced listener distribution, BPF reuseport selftests, graceful listener removal, connection migration behavior, and TCP syncookie overflow handling for reuseport groups.
