# Research: sources/linux/net/netfilter/nft_set_rbtree.c

## Purpose
`nft_set_rbtree.c` implements an nftables interval set backend using an ordered red-black tree for updates and a compact RCU-published interval array for fast lookup. It supports interval sets, maps, objects, timeouts, transaction commit/abort, and size accounting that hides start/end implementation details from userspace.

## Important APIs/Data Structures
`struct nft_rbtree` contains the tree root, rwlock, active `struct nft_array`, pending `array_next`, overlap-detection cookie state, GC timestamp, and expired list. `struct nft_rbtree_elem` embeds `struct nft_elem_priv`, an rb node or list node, and `struct nft_set_ext`. `struct nft_array_interval` and `struct nft_array` represent the lookup blob. The backend is exported as `nft_set_rbtree_type`.

## Control Flow
Lookup uses the RCU-published array and `bsearch()` to find the interval containing the key, then rejects expired starts. Insert ensures `array_next` has capacity, then under write lock descends the tree, scans ordered active elements to detect exact and partial overlaps, performs opportunistic GC for expired elements, and links the accepted node. Deactivate searches by key and interval-end/start flag, marks the matched element inactive, and uses a cookie to ensure paired interval updates are consistent. Remove erases a node under write lock.

Commit rebuilds `array_next` by reverse-walking the tree from low to high intervals, publishes it with `rcu_replace_pointer()`, schedules the old array for RCU free, and queues expired elements. Abort frees `array_next`. GC scans expired interval starts, removes paired end elements first, and queues both for later destruction.

## Dependencies
The file depends on Linux rbtree, bsearch, RCU, rwlocks, nf_tables interval flags, generation masks, timeout/GC helpers, commit mutex assumptions, and netlink set description sizing.

## Integration Points
`nft_set_rbtree_type` is selected for single-field interval-capable sets and supports maps, objects, and timeouts. The lookup array is a dataplane-facing representation derived from the update tree at commit time. `ksize`, `usize`, and `adjust_maxsize` adapt userspace element counts to the two-node interval representation.

## Risks
Overlap detection is complex because elements are stored in reverse order and intervals are represented by separate start/end nodes. Commit must rebuild a correctly sorted array or lookup correctness is lost. GC removes interval pairs and must not publish pointers to freed elements before RCU grace periods. The local snapshot includes an extra `read_unlock(&priv->lock)` in the read walk path and an unusual brace shape in insert overlap logic, both notable build/review risks in this corpus.

## Test/Build Signals
Tests should cover singleton and interval insertions, exact duplicate handling, partial overlap rejection, anonymous adjacent interval packing, deletion of start/end pairs, flush, timeout GC, commit/abort array publication, lookup boundary behavior, get with `NFT_SET_ELEM_INTERVAL_END`, max-size adjustment for the all-zero no-match element, and concurrent read lookup under RCU.
