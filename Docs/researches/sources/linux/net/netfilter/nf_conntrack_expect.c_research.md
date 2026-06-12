# Research: sources/linux/net/netfilter/nf_conntrack_expect.c

## Purpose
`nf_conntrack_expect.c` manages conntrack expectations: temporary or permanent descriptions of related future connections created by helpers. It hashes expectations, enforces helper policies and global limits, matches incoming tuples, emits expectation events, exposes procfs iteration, and initializes global/per-net expectation resources.

## Important APIs/Data Structures
Global state includes `nf_ct_expect_hash`, `nf_ct_expect_hsize`, `nf_ct_expect_max`, an expectation slab cache, and a siphash key. `struct nf_conntrack_expect` records tuple/mask, master conntrack, helper pointers, class, flags, timeout timer, net namespace, zone, NAT saved fields, and list nodes.

Exported APIs include `nf_ct_expect_alloc()`, `nf_ct_expect_init()`, `nf_ct_expect_related_report()`, `nf_ct_expect_find_get()`, `nf_ct_find_expectation()`, `nf_ct_remove_expectations()`, `nf_ct_unexpect_related()`, iterate-destroy helpers, per-net init/fini, and global init/fini.

## Control Flow
Helpers allocate and initialize an expectation from a master conntrack. `nf_ct_expect_related_report()` locks `nf_conntrack_expect_lock`, calls `__nf_ct_expect_check()` to remove equivalent expectations, reject clashes, enforce per-class helper limits and global table limits, then inserts the expectation, starts its timer, links it to the master helper list and global hash, increments counters, and reports an IPEXP_NEW event.

Incoming-flow creation in conntrack core calls `nf_ct_find_expectation()`, which finds an active expectation by tuple, verifies the master is confirmed and not dying, takes a master reference, and either returns a permanent/reference-only expectation or unlinks a one-shot expectation by deleting its timer. Timer expiry unlinks and drops references. Cleanup paths iterate the hash and remove matching expectations under the global expectation lock.

## Dependencies
This file depends on conntrack core locking and hash allocation, helper policy data, event cache, tuple and zone comparison helpers, procfs/seq_file support, timers, RCU, slab caches, siphash, and net namespace proc ownership.

## Integration Points
Protocol helpers such as FTP and Amanda create expectations here. Conntrack core consumes expectations during new flow allocation and removes a master's expectations during destruction. Event notifiers receive expectation lifecycle events. Procfs optionally exposes `/proc/net/nf_conntrack_expect` per namespace.

## Risks
Expectation matching uses tuple masks, zones, and net namespaces, so mask or zone mistakes can overmatch related connections. Master lifetime is delicate: `nf_ct_find_expectation()` must avoid unconfirmed or dying masters and manage references precisely. Timers, RCU freeing, and event reporting require the expectation lock. Helper policy eviction of the oldest expectation can surprise protocols if max limits are too low. The provided source has a duplicated function signature line in `nf_ct_expect_iterate_net()`, a clear build-signal concern.

## Test/Build Signals
Build signals include expectation hash sizing from conntrack table size, slab and hash allocation, and optional procfs creation. Runtime tests should cover one-shot and permanent expectations, timeout expiry, duplicate/clash handling, helper max_expected eviction, namespace filtering, zone-aware matching, procfs output, event reports, and cleanup during helper/module/netns teardown.
