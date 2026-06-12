# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_filter.c

## Purpose

`cxgb4_filter.c` implements Chelsio cxgb4 packet filter programming for TCAM-backed filters, high-priority filters, server filters, and T6 hash/exact-match filters. It validates user/kernel filter specifications, allocates filter resources, emits firmware or CPL work requests, tracks asynchronous completion, reads filter counters, and releases hardware/software resources on deletion.

The file is the filter engine behind ethtool ntuple, traffic-control offloads, and server/offload connection steering paths which need hardware packet classification.

## Important APIs and Data Structures

- `struct ch_filter_specification`: input/output filter contract used throughout the file. It carries match fields, masks, action, steering queue, VLAN/MAC rewrite options, NAT parameters, priority, IPv4/IPv6 type, and hash-filter selection.
- `struct filter_entry`: per-installed-filter state. This file manages `fs`, `tid`, `dev`, `ctx`, `valid`, `pending`, `locked`, and resource pointers such as `l2t` and `smt`.
- `struct filter_ctx`: completion context used by synchronous wrappers. The async handlers set `result`, optional `tid`, and complete the operation.
- `struct tid_info`: owns normal filter tables, high-priority filter tables, hash TID table, bitmaps, base indices, and lock-protected allocation state.
- Public filter APIs implemented here include `cxgb4_get_filter_counters()`, `cxgb4_get_free_ftid()`, `is_filter_exact_match()`, `__cxgb4_set_filter()`, `__cxgb4_del_filter()`, `cxgb4_set_filter()`, `cxgb4_del_filter()`, `filter_rpl()`, `hash_filter_rpl()`, `hash_del_filter_rpl()`, `clear_filter()`, `clear_all_filters()`, and `init_hash_filter()`.
- Header-declared APIs exported to nearby driver code include `set_filter_wr()`, `delete_filter()`, `writable_filter()`, and `init_hash_filter()`.

## Control Flow

Filter creation starts in `cxgb4_set_filter()` for synchronous callers or `__cxgb4_set_filter()` for callers that supply a completion context. The function fills default masks, validates requested match/action fields against adapter TP configuration, resolves direct-steering queue IDs, checks slot range/alignment, reserves bitmap slots, translates PF/VF or encapsulation matching into the hardware outer-VLAN representation, optionally obtains IPv6 CLIP state, stores the specification in a `filter_entry`, assigns the hardware TID, and sends a firmware filter work request through `set_filter_wr()`.

`set_filter_wr()` builds an `FW_FILTER_WR` or `FW_FILTER2_WR`. Before sending, it allocates L2T state for destination MAC/VLAN rewrite and SMT state for source MAC rewrite. It then packs all match values, masks, actions, steering fields, rewrite flags, hit-counting, NAT fields when supported, marks the entry pending, selects the work-request Tx queue from ingress port bits, and submits with `t4_ofld_send()`.

TCAM deletion flows through `cxgb4_del_filter()` or `__cxgb4_del_filter()`. Deletion checks range, lock, pending state, and validity; clears the reserved bitmap slot before sending a delete work request; and attaches the caller's `filter_ctx` for completion. `delete_filter()` and `del_filter_wr()` provide lower-level deletion helpers.

Firmware replies arrive at `filter_rpl()`, dispatched from the main driver's firmware event queue. The handler maps reply TID back to high-priority or normal filter tables, detaches the `filter_ctx`, and distinguishes added, deleted, and error cookies. Add success clears `pending` and sets `valid`; delete success calls `clear_filter()`; error logs and clears the entry.

Hash filter creation is separate. `is_filter_exact_match()` first determines whether a specification can use T6 hash hardware by checking hash-filter availability, address/port exactness, no unsupported tunnel VNI matching, and whether the tuple mask equals the hardware hash mask. `cxgb4_set_hash_filter()` then allocates a standalone `filter_entry`, reserves an ATID, allocates rewrite/MPS/CLIP resources, emits `CPL_ACT_OPEN_REQ` or `CPL_ACT_OPEN_REQ6`, and leaves the entry pending. `hash_filter_rpl()` converts successful active-open replies into real TIDs, inserts them in the TID table, configures TCB fields for counters, rewrite flags, NAT, direct steering, drop, or loopback, and completes the context. Failure frees resources and the ATID. Hash deletion uses `cxgb4_del_hash_filter()`, which sends a combined ULP work request to redirect RSS info and abort the TID; `hash_del_filter_rpl()` clears resources, removes the TID, frees the entry, and completes success.

Filter counting uses `get_filter_count()`, which maps a filter index to a `filter_entry`, computes the TCB address from `TP_CMM_TCB_BASE_A`, and reads packet/byte counters through `t4_memory_rw()` under `win0_lock`. T4 lacks byte counts, so byte count is reported as zero there.

## Dependencies

- Linux networking and IPv6 helpers: `<net/ipv6.h>`, `struct net_device`, `ipv6_addr_type()`, completions, SKBs, spinlocks, and error codes.
- cxgb4 core definitions from `cxgb4.h`, including `struct adapter`, `struct port_info`, TID helpers, queue structures, and chip/version predicates.
- Firmware/CPL/TCB encodings from `t4_msg.h`, `t4_tcb.h`, `t4fw_api.h`, `t4_regs.h`, `t4_values.h`, and filter work-request macros.
- Hardware resource managers: `clip_tbl.h` for IPv6 CLIP entries, `l2t.h` for L2 rewrite entries, and `smt.h` for source MAC table entries.
- Send and memory access helpers such as `t4_ofld_send()`, `t4_mgmt_tx()`, `t4_memory_rw()`, `t4_alloc_encap_mac_filt()`, and `t4_free_encap_mac_filt()`.

## Integration Points

- `cxgb4_main.c` includes `cxgb4_filter.h`, calls `init_hash_filter()` during adapter capability setup, calls `clear_all_filters()` during remove, initializes/cleans ethtool filters, and dispatches firmware event queue replies to `filter_rpl()`, `hash_filter_rpl()`, and `hash_del_filter_rpl()`.
- `cxgb4_main.c` server-filter helpers call `set_filter_wr()`, `delete_filter()`, `writable_filter()`, and `clear_filter()` to implement offload-listen steering.
- Traffic-control and ethtool paths outside this subset likely call `__cxgb4_set_filter()`, `__cxgb4_del_filter()`, `cxgb4_get_free_ftid()`, and `is_filter_exact_match()` based on the public function names and initialized ethtool/tc structures in `cxgb4_main.c`.
- Hardware state is split between software tables/bitmaps and asynchronous firmware state. Correctness depends on `pending`, `valid`, `locked`, and context-completion handling staying consistent across request and reply paths.

## Risks

- Filter slot accounting is chip-sensitive: IPv6 consumes four slots before T6 and two on T6, while IPv4 can overlap invalid portions. Alignment and bitmap reservation bugs can corrupt adjacent filters.
- PF/VF, outer VLAN, and encapsulation index share hardware fields. `validate_filter()` rejects incompatible combinations and later translates fields, so any new match mode must preserve those constraints.
- Resource cleanup spans L2T, SMT, CLIP, MPS encapsulation MAC filters, ATIDs, TIDs, and bitmaps. Error-path omissions can leak scarce hardware resources or leave stale matches installed.
- Asynchronous operations can timeout in synchronous wrappers even if firmware completes later. Callers must tolerate `pending` filters and eventual reply cleanup.
- Hash filters require exact masks matching TP hash configuration and are T6-only. Misclassifying a rule as hash-capable can produce lookup misses or insertion failures.
- `clear_all_filters()` iterates hash TID ranges and TCAM tables during shutdown; races with concurrent filter operations are guarded mostly by device teardown ordering and `pending` checks, so ordering remains important.

## Test and Build Signals

- Build signals include successful compilation with all included headers, correct availability of `FW_FILTER2_WR` fields when `filter2_wr_support` is used, and no missing prototypes against `cxgb4_filter.h`.
- Runtime signals for TCAM filters are successful `cxgb4_set_filter()`/`cxgb4_del_filter()` completion within `10 * HZ`, valid `ctx.result`, and firmware replies with `FW_FILTER_WR_FLT_ADDED` or `FW_FILTER_WR_FLT_DELETED`.
- Runtime signals for hash filters are `CPL_ERR_NONE` active-open replies, valid TID insertion, no `CPL_ERR_TCAM_FULL`, and successful abort reply cleanup.
- Counter tests should verify T4 reports byte count as zero and newer chips read byte and packet counts from the expected TCB words.
- Negative-path tests should cover unsupported match fields, out-of-range ports, invalid direct-steering queues, IPv6 slot alignment, hash exact-match rejection, pending/locked filter deletion, and resource-allocation failures.
