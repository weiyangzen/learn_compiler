# Research: sources/linux/kernel/bpf/reuseport_array.c

## Purpose
This file implements the BPF reuseport socket array map. It stores RCU-protected socket pointers that BPF reuseport selection logic can use, and manages bidirectional lifetime links through `sk_user_data`.

## Important APIs/Data Structures
`struct reuseport_array` embeds `struct bpf_map` and a flexible RCU pointer array of `struct sock *`. Key APIs include `bpf_sk_reuseport_detach()`, `bpf_fd_reuseport_array_lookup_elem()`, `bpf_fd_reuseport_array_update_elem()`, and map ops in `reuseport_array_ops`.

## Control Flow
Allocation validates value size through `reuseport_array_alloc_check()` and allocates a zeroed pointer array. Lookup bounds-checks the key and returns the RCU socket pointer. Update converts the supplied fd, validates socket protocol/family/type/reuseport state and flags, takes `reuseport_lock` and the new socket callback lock, revalidates, stores a flagged pointer to the array slot in `sk_user_data`, and RCU-assigns the socket into the map; replaced sockets have `sk_user_data` cleared. Delete removes a socket from a slot under `reuseport_lock` and clears `sk_user_data`. Free walks all slots under RCU and callback locks to clear socket backreferences before freeing the array. Detach is called from socket teardown with `reuseport_lock` held and clears the corresponding array slot.

## Dependencies
The implementation depends on socket reuseport internals, `reuseport_lock`, `sk_callback_lock`, RCU socket lifetime, socket fd lookup, array map allocation checks, BTF IDs, and socket cookie generation.

## Integration Points
Reuseport BPF helpers use the array to redirect traffic to selected sockets. Syscall fd-based update/lookup helpers convert between fds/cookies and socket pointers. Socket close/disconnect paths call `bpf_sk_reuseport_detach()` to sever map references.

## Risks
The main risk is lifetime and locking: map free intentionally does not take `reuseport_lock`, so it relies on `sk_callback_lock` and `sk_user_data` clearing to avoid use-after-free. Updates must reject sockets already carrying user data. Protocol and hashed/reuseport requirements are necessary for helper safety under RCU.

## Test/Build Signals
Build signals include reuseport and socket diagnostic headers plus BTF map ID generation. Runtime tests should cover UDP/TCP IPv4/IPv6 sockets, invalid fd/value sizes, `BPF_NOEXIST`/`BPF_EXIST`, delete and close races, socket cookie lookup, get-next-key iteration, and map free with live sockets.
