# Research: sources/linux/net/ipv4/inet_fragment.c

## Purpose

`inet_fragment.c` provides protocol-neutral fragment queue management used by IPv4, IPv6, and related netfilter reassembly users. It owns fragment queue slab setup, per-network fragment directory allocation and teardown, rhashtable lookup/creation, queue killing/destruction, memory accounting, overlap/duplicate insertion logic, and reassembly list construction from red-black-tree fragment runs.

## Important APIs/Data Structures

- Exported APIs include `inet_frags_init()`, `inet_frags_fini()`, `fqdir_init()`, `fqdir_pre_exit()`, `fqdir_exit()`, `inet_frag_find()`, `inet_frag_kill()`, `inet_frag_queue_flush()`, `inet_frag_destroy()`, `inet_frag_queue_insert()`, `inet_frag_reasm_prepare()`, `inet_frag_reasm_finish()`, and `inet_frag_pull_head()`.
- `struct inet_frags` describes a protocol's fragment cache, queue size, constructor/destructor, expire callback, and rhashtable parameters.
- `struct fqdir` is the per-net fragment directory with rhashtable, thresholds, timeout, memory accounting, dead flag, and delayed destruction work.
- `struct inet_frag_queue` carries the rhashtable node, rb-tree of fragments, timer, lock, refcount, flags, length/meat accounting, timestamp, and queue key.
- `struct ipfrag_skb_cb` overlays `skb->cb` with IPv4/IPv6 control data plus fragment-run metadata: `next_frag`, `frag_run_len`, and `ip_defrag_offset`.
- `ip_frag_ecn_table` defines RFC 3168 ECN merge semantics for reassembled packets and marks invalid combinations as drop.

## Control Flow

- Protocol init calls `inet_frags_init()` to create the queue slab and initialize a refcount/completion. Per-net init calls `fqdir_init()` to allocate an rhashtable-backed directory and hold a reference to the shared fragment family.
- `inet_frag_find()` refuses creation when high threshold is zero or memory exceeds it, looks up an existing queue, or creates a new queue with a timer and two base references: hash table and timer.
- `fqdir_pre_exit()` prevents new queue creation by setting high threshold to zero, marks the directory dead, and flushes incomplete queues under their locks. `fqdir_exit()` destroys the rhashtable asynchronously, then RCU-barriers before freeing fqdirs and dropping the family reference.
- `inet_frag_kill()` cancels the timer if possible, marks the queue complete, removes it from rhashtable unless the fqdir is dead, and reports how many references should be dropped by the caller.
- `inet_frag_queue_insert()` stores fragments in an rb-tree, grouping adjacent tail fragments into "runs". It accepts ordered tail appends, inserts sparse fragments through binary search, ignores exact duplicates, and rejects overlaps.
- `inet_frag_reasm_prepare()` makes the zero-offset skb the head, morphing or cloning when the completing skb is not already the rb-tree head, handles head frag-list splitting, and preserves socket write-memory accounting for TX-owned skbs.
- `inet_frag_reasm_finish()` walks runs in offset order, coalesces where allowed, builds the final `frag_list`, updates checksum state and timestamps, and subtracts fragment memory accounting.

## Dependencies

- Uses rhashtable, rbtrees, timers, RCU callbacks/barriers, workqueues, skb frag-list/coalescing helpers, netfilter conntrack reset (`nf_reset_ct()`), socket write-memory accounting, and protocol-supplied constructors/destructors/hash parameters.
- Depends on `net/inet_frag.h`, IPv4/IPv6 skb control block layouts, and ECN helpers.

## Integration Points

- `ip_fragment.c` supplies the IPv4-specific queue type, hash key, timer expiry, constructor/destructor, and reassembly policy.
- IPv6 reassembly and netfilter users share this generic insertion/reassembly/lifetime machinery.
- Per-net namespace teardown invokes `fqdir_pre_exit()` and `fqdir_exit()` from protocol pernet operations.
- SKB consumers call `inet_frag_pull_head()` during timeout ICMP generation when they need to recover the first fragment from the rb-tree.

## Risks

- Fragment overlap handling is security-sensitive; accepting partial overlaps can reintroduce reassembly ambiguity vulnerabilities.
- Queue lifetime relies on precise refcount accounting between timer, hash table, RCU destruction, dead fqdir state, and callers. A missing `inet_frag_putn()` can leak queues; an extra put can free live queues.
- `skb->cb`, `skb->rbnode`, and `skb->dev` reuse requires careful ordering and barriers; callers must not assume all fields survive queue insertion.
- Reassembly with socket-owned TX skbs must repair `sk_wmem_alloc`; mistakes can leak or underflow socket memory accounting.

## Test/Build Signals

- Build validation should include IPv4 and IPv6 fragment users and netfilter configurations.
- Runtime signals include successful reassembly, duplicate fragment drop, overlap queue kill, timeout flush, per-net namespace teardown under queued fragments, ECN merge/drop behavior, and memory threshold refusal.
- Packetdrill or packet generators can validate tail-run append, out-of-order sparse insertion, `frag_list` construction, checksum downgrade, and SKB drop reasons.
