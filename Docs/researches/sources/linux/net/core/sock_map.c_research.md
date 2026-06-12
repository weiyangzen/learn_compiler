# Research: sources/linux/net/core/sock_map.c

## Purpose

`sock_map.c` implements BPF sockmap and sockhash map types, their update/delete/lookup operations, BPF helper prototypes for sock redirection, BPF link attachment to maps, map iteration targets, and teardown hooks that restore protocol callbacks when sockets leave maps. It is the central bridge between BPF programs and socket-level stream/message redirection.

## Important APIs/Data Structures

The array-backed sockmap uses `struct bpf_stab`, containing `struct bpf_map`, a `struct sock **sks` array, attached `struct sk_psock_progs`, and a spinlock. The hash-backed sockhash uses `struct bpf_shtab`, bucket structures, and keyed `struct bpf_shtab_elem` links. Socket linkage goes through `struct sk_psock`, `struct sk_psock_link`, and map-specific link callbacks.

Externally visible APIs include `sock_map_get_from_fd`, `sock_map_prog_detach`, `sock_map_update_elem_sys`, `sock_map_bpf_prog_query`, `sock_map_unhash`, `sock_map_destroy`, `sock_map_close`, and `sock_map_link_create`. BPF helper prototypes include `bpf_sock_map_update_proto`, `bpf_sock_hash_update_proto`, `bpf_sk_redirect_map_proto`, `bpf_sk_redirect_hash_proto`, `bpf_msg_redirect_map_proto`, and `bpf_msg_redirect_hash_proto`.

## Control Flow

Map creation validates key/value sizes and flags, allocates map storage, and initializes locks. User updates resolve a socket fd, reject unsuitable protocols, lock the socket, validate state, and dispatch to either `sock_map_update_common` or `sock_hash_update_common`. BPF-program updates pass a kernel socket directly from sockops context. Linking a socket increments references to currently attached parser/verdict programs, obtains or initializes a `sk_psock`, installs programs, replaces protocol callbacks through `psock_update_sk_prot`, and starts stream parser or verdict handling as needed.

Deletion removes the map entry under the map lock, unlinks the corresponding psock link, and stops stream/parser/verdict handling when the removed map supplied those programs. Map free synchronizes RCU, walks entries, removes links while holding socket context, then synchronizes again before freeing storage.

BPF link attachment uses `sockmap_mutex` to serialize attach, detach, and program update. The `sock_map_close`, `sock_map_destroy`, and `sock_map_unhash` hooks remove all psock links, stop psock work, avoid recursive callback invocation, and then call the saved protocol operation.

## Dependencies

The file depends on BPF core APIs, BTF IDs, skmsg/psock infrastructure, jhash, workqueue, sock_diag cookies, UDP/TCP/socket helpers, RCU, and socket protocol callbacks. It also depends on socket state predicates such as TCP established/listen checks, stream UNIX and vsock suitability, and map type dispatch between sockmap and sockhash.

## Integration Points

Sockmap integrates with BPF syscalls for map ops and link creation, with BPF helpers used by sockops/sk_skb/sk_msg programs, with `sk_psock` for protocol callback replacement, with BPF iterators through the `"sockmap"` target, and with generic socket teardown via exported `sock_map_unhash`, `sock_map_destroy`, and `sock_map_close`. It also uses socket cookies for syscall lookups that expose a stable identifier instead of a socket pointer.

## Risks

The highest risks are lifetime, lock-order, and callback restoration bugs. A socket can be present in multiple links, programs can be attached either directly or via BPF links, and maps can disappear while links still exist. The code relies on `sockmap_mutex`, per-map spinlocks, socket locks, psock link locks, RCU synchronization, and reference-counted BPF programs all being paired correctly. State gating is security-sensitive: redirects are disallowed for unsupported states, vsock ingress/message cases, and conflicting stream/skb verdict combinations.

## Test/Build Signals

This file is controlled by BPF-related build configuration and registers the sockmap BPF iterator with `late_initcall(bpf_sockmap_iter_init)`. Useful signals include BPF map create/update/delete/lookup behavior for both map types, BPF link attach/detach/update/query behavior, redirect helper return values (`SK_PASS`/`SK_DROP`), successful restoration of protocol callbacks on close/unhash/destroy, and iterator output for sockmap/sockhash entries.
