# Research: sources/linux/kernel/bpf/devmap.c

## Purpose

This file implements BPF devmap and devmap_hash map types used by XDP redirect helpers. It stores destination network devices, optional devmap-attached XDP programs, and lockless/RCU datapath lookup paths for fast packet redirect, multicast redirect, and driver flush handling.

## Important APIs/data structures

- `struct xdp_dev_bulk_queue` is the per-CPU transmit queue attached to each capable net device. It batches `xdp_frame` pointers, tracks ingress device and optional XDP program, and uses `local_lock_t`.
- `struct bpf_dtab_netdev` is a map element containing the destination `net_device`, hash node, optional `bpf_prog`, RCU head, key/index, and user-visible `bpf_devmap_val`.
- `struct bpf_dtab` embeds `struct bpf_map` and stores either an array `netdev_map` for `BPF_MAP_TYPE_DEVMAP` or hash buckets plus `index_lock` for `BPF_MAP_TYPE_DEVMAP_HASH`.
- Public map ops are `dev_map_ops` and `dev_map_hash_ops`.
- Datapath entry points include `dev_xdp_enqueue()`, `dev_map_enqueue()`, `dev_map_enqueue_multi()`, `dev_map_generic_redirect()`, `dev_map_redirect_multi()`, and `__dev_flush()`.

## Control flow

Allocation validates key/value sizes, flags, and hash capacity, initializes map metadata as read-only from BPF programs, then allocates either an array of RCU pointers or hash buckets. Each map is added to the global `dev_map_list` so netdevice unregister notifications can remove stale devices.

Lookup for devmap array checks key bounds and RCU-dereferences `netdev_map[key]`. Hash lookup indexes the bucket by `key & (n_buckets - 1)` and walks the RCU hlist for `idx == key`. `get_next_key` implementations walk array indexes or hash buckets.

Update validates flags, copies `bpf_devmap_val`, and either clears an array slot for ifindex zero or allocates a new `bpf_dtab_netdev`. Allocation resolves the destination netdev, optionally resolves an XDP devmap program fd, checks attach type `BPF_XDP_DEVMAP`, stores program id, and returns a new element. Array update swaps the RCU pointer with `xchg()` and frees the old element after RCU. Hash update holds `index_lock`, replaces or inserts an hlist node, enforces `max_entries`, and frees old elements after unlocking.

The XDP datapath queues frames with `__xdp_enqueue()`, which checks device XDP transmit capabilities, scatter-gather support, and forwarding constraints. `bq_enqueue()` appends frames to the per-CPU bulk queue and links the queue onto the net context flush list. `__dev_flush()` later transmits queued frames with `ndo_xdp_xmit()` and clears queue state. If an element carries an XDP program, `dev_map_bpf_prog_run()` runs it before transmit and drops frames for non-pass actions.

Multicast redirect scans all map entries, optionally excludes ingress and upper devices, clones all but the last frame or skb, and consumes the original on the final destination. Generic skb redirect follows similar clone-last logic with `dev_map_generic_redirect()`.

The netdevice notifier allocates per-CPU bulk queues on device register when `ndo_xdp_xmit` exists and removes map entries referencing a device on unregister using RCU-safe array compare-exchange or hash removal under `index_lock`.

## Dependencies

This file depends on XDP core types and helpers, netdevice lifetime/refcounting, BPF map infrastructure, BPF program fd lookup/compatibility checks, RCU, per-CPU local locks, tracepoints, and netdevice notifier registration.

## Integration points

`map_redirect` connects devmap map ops to `__bpf_xdp_redirect_map()`. `__dev_flush()` is called by XDP flush paths after NAPI processing. The optional devmap XDP program path integrates with `BPF_XDP_DEVMAP` attach type. Netdevice registration integrates by installing `xdp_bulkq`, and unregister integrates by cleaning all devmap references. Tracepoints observe devmap transmit and exception outcomes.

## Risks

Correctness depends on RCU lifetime and flush ordering: map entries must not be freed while NAPI or syscall readers still hold references. Hash and array maps use different synchronization, so item counts and removal behavior must stay aligned. Multicast clone paths can partially enqueue before allocation failure. Optional devmap programs change packet semantics and must be map-compatible. Unregister races are subtle because user updates, BPF redirects, and notifier cleanup can overlap.

## Test/build signals

Build coverage should include both `BPF_MAP_TYPE_DEVMAP` and `BPF_MAP_TYPE_DEVMAP_HASH`, XDP support, BTF map IDs, and netdevice notifier paths. Runtime tests should cover create validation, update/delete/lookup/get_next_key, ifindex zero deletion for array maps, invalid program fd or attach type, XDP redirect and flush, generic skb redirect, multicast with ingress exclusion, device unregister cleanup, scatter-gather capability rejection, and map memory accounting.
