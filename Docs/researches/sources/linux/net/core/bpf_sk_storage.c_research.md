# Research: sources/linux/net/core/bpf_sk_storage.c

## Purpose

This file implements BPF socket local storage for `struct sock`. It provides the `BPF_MAP_TYPE_SK_STORAGE` map operations, BPF helper implementations for getting and deleting per-socket storage, socket clone/free handling, sock-diag netlink dumping, and BPF iterator support over socket-storage map contents.

## Important APIs/Data Structures

- `DEFINE_BPF_STORAGE_CACHE(sk_cache)` declares the allocator/cache used by socket local-storage elements.
- `bpf_sk_storage_lookup()`, `bpf_sk_storage_del()`, `bpf_sk_storage_free()`, and `bpf_sk_storage_clone()` are the core socket-storage lifecycle helpers.
- `bpf_fd_sk_storage_lookup_elem()`, `bpf_fd_sk_storage_update_elem()`, and `bpf_fd_sk_storage_delete_elem()` implement userspace map operations keyed by socket file descriptor.
- `sk_storage_map_ops` wires the map type into generic BPF map infrastructure, including allocation, free, lookup, update, delete, BTF validation, memory accounting, and owner-storage pointer callbacks.
- `bpf_sk_storage_get_proto`, `bpf_sk_storage_get_cg_sock_proto`, `bpf_sk_storage_delete_proto`, and tracing variants describe verifier-visible helper signatures.
- `struct bpf_sk_storage_diag` stores a flexible array of referenced maps requested by sock-diag dumping.
- `bpf_sk_storage_diag_alloc()`, `bpf_sk_storage_diag_free()`, and `bpf_sk_storage_diag_put()` manage netlink diagnostic requests and replies.
- `struct bpf_iter_seq_sk_storage_map_info`, `bpf_sk_storage_map_seq_ops`, and `bpf_sk_storage_map_reg_info` expose socket-storage map entries through the BPF iterator framework.

## Control Flow

Map lifecycle starts through `sk_storage_map_ops`: allocation and validation are delegated to generic BPF local-storage helpers with `sk_cache`, while `bpf_sk_storage_charge()` and `bpf_sk_storage_uncharge()` account storage against `sk->sk_omem_alloc` using the socket namespace `sysctl_optmem_max`.

Userspace map operations treat the map key as an integer socket file descriptor. Lookup/update/delete call `sockfd_lookup()`, operate on `sock->sk`, then release the socket with `sockfd_put()`. Iteration through `get_next_key` is intentionally unsupported and returns `-ENOTSUPP`.

BPF helpers require an RCU read-side context and a full socket. `bpf_sk_storage_get()` first tries an existing lookup; when creation is requested, it takes a nonzero socket reference before calling `bpf_local_storage_update()` so storage is not added to a socket already being destroyed. `bpf_sk_storage_delete()` similarly takes a temporary socket reference before unlinking an element.

Socket teardown calls `bpf_sk_storage_free()`, which destroys all local storage attached to `sk->sk_bpf_storage` and subtracts any charged memory from `sk_omem_alloc`. Socket cloning initializes the new socket pointer to `NULL`, scans the old socket storage under RCU, copies only maps marked `BPF_F_CLONE`, takes a live map reference with `bpf_map_inc_not_zero()`, allocates a copied element, and links it into newly allocated or existing local storage for the child socket.

Tracing helper variants reject hard IRQ and NMI contexts and are limited by `bpf_sk_storage_tracing_allowed()`, which prevents programs attached to `bpf_sk_storage*` functions from recursively using the helpers.

Sock-diag flow parses requested storage map FDs into `struct bpf_sk_storage_diag`, validates capability and map type, rejects duplicate maps, then emits nested netlink attributes containing map IDs and copied map values. If no map list is requested, `bpf_sk_storage_diag_put_all()` dumps all storage entries on the socket.

BPF iterator flow attaches to a specific `BPF_MAP_TYPE_SK_STORAGE` map, then scans local-storage map buckets under RCU. The sequence callbacks track bucket index and skipped element count so iteration can continue across `seq_file` calls while exposing `map`, `sk`, and `value` to the iterator program.

## Dependencies

This file depends heavily on the generic BPF local-storage layer through `bpf_local_storage_*`, `bpf_selem_*`, `SDATA()`, and `SELEM()`. It also depends on socket core definitions from `<net/sock.h>`, BPF verifier and map interfaces from `<linux/bpf.h>` and BTF headers, netlink attribute helpers for sock diagnostics, RCU primitives including migrate-safe read locks, and `sockfd_lookup()` for FD-based map operations.

## Integration Points

- Built by `sources/linux/net/core/Makefile` when `CONFIG_BPF_SYSCALL` is enabled.
- Exports socket-storage free, diagnostic allocation/free/put, and map operation structures for use by socket destruction, socket cloning, BPF map syscalls, and sock-diag code.
- Integrates with the BPF verifier through `struct bpf_func_proto` declarations and BTF socket IDs.
- Integrates with netlink diagnostics by producing `SK_DIAG_BPF_STORAGE*` attributes.
- Registers the `bpf_sk_storage_map` iterator at late init with `late_initcall()`.

## Risks

- RCU and socket reference lifetimes are central: creating or deleting storage without a nonzero socket ref could race with socket destruction.
- Clone handling must drop map references on every error path and intentionally leaves cleanup of partially cloned state to the caller through `bpf_sk_storage_free()`.
- Memory accounting is tied to `sk_omem_alloc`; missed uncharge paths would create socket memory leaks, while double uncharge would corrupt accounting.
- Copying values containing `BPF_SPIN_LOCK` must use locked copy helpers; using the plain copy path would be unsafe for such map values.
- Diagnostic dumping continues after `-EMSGSIZE` to compute the required size, so changes must preserve the distinction between data emission and size calculation.
- Iterator scanning over mutable hash buckets relies on RCU, bucket/skip state, and local-storage backpointers; changes here risk missed entries, stale owners, or unbalanced RCU unlocks.

## Test/Build Signals

- Compile coverage requires `CONFIG_BPF_SYSCALL=y` or equivalent inclusion from the Makefile.
- BPF map syscall tests should cover create, FD-keyed lookup/update/delete, unsupported `get_next_key`, and BTF validation for socket-storage maps.
- Runtime helper coverage should exercise `bpf_sk_storage_get()` with and without creation, deletion, cloning with `BPF_F_CLONE`, and socket teardown cleanup.
- Diagnostic coverage should request zero maps, one map, duplicate maps, non-storage maps, invalid FDs, and too-small netlink buffers.
- Iterator coverage should attach to a socket-storage map, validate exposed `sk` and value pointers, and run while entries are concurrently added or removed.
