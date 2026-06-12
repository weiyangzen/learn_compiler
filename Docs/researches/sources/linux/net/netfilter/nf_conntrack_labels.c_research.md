# Research: sources/linux/net/netfilter/nf_conntrack_labels.c

## Purpose
`nf_conntrack_labels.c` manages bit labels stored in a conntrack extension. It provides atomic label replacement, per-network label-user accounting, and event notification when labels change.

## Important APIs/Data Structures
- `replace_u32()` atomically transforms one 32-bit label word with a compare-and-exchange loop.
- `nf_connlabels_replace()` updates label words from caller-provided data and optional masks, truncating to the extension size and padding remaining words to zero.
- `nf_connlabels_get()` reserves label usage in a network namespace after validating the requested bit index fits `NF_CT_LABELS_MAX_SIZE`.
- `nf_connlabels_put()` releases a namespace label-use reference.
- `struct nf_conn_labels` is obtained through `nf_ct_labels_find(ct)` and contains the `bits` array being modified.
- Label changes emit `IPCT_LABEL` through `nf_conntrack_event_cache()`.

## Control Flow
- Label replacement first locates the labels extension; absence returns `-ENOSPC`.
- The requested word count is capped to the extension's `bits` capacity.
- Each requested word is atomically updated. Without a mask, the replacement mask is zero, so the new word replaces the old word. With a mask, the code preserves masked-off bits through the `replace_u32()` transformation.
- Remaining words are padded to zero with atomic updates.
- If any requested word changed, a cached conntrack label event is emitted.
- Namespace label acquisition validates bounds, increments `net->ct.labels_used`, and warns on counter underflow/overflow anomalies. Release decrements and warns if negative.

## Dependencies
- Conntrack label extension API from `nf_conntrack_labels.h`.
- Conntrack event cache API from `nf_conntrack_ecache.h`.
- Kernel atomics via `cmpxchg()` and per-net atomic counters.

## Integration Points
- Conntrack netlink uses `nf_connlabels_replace()` to apply `CTA_LABELS` and `CTA_LABELS_MASK` attributes.
- Other netfilter subsystems can call `nf_connlabels_get()` and `nf_connlabels_put()` when they need label extension availability in a network namespace.
- The emitted `IPCT_LABEL` event integrates with conntrack event delivery.

## Risks
- Callers must ensure the labels extension exists before replacement; this function does not allocate it.
- Mask semantics are compact but easy to misuse: the function inverts caller masks before passing them to `replace_u32()`.
- Concurrent label writers are supported at word granularity, but multi-word updates are not transactionally atomic as a set.
- Incorrect label-use accounting can leave namespace state inconsistent; warnings catch some but not all misuse.

## Test/Build Signals
- Unit-style coverage should verify replacement with and without masks, truncation when `words32` exceeds extension capacity, zero padding of trailing words, and event emission only on actual changes.
- Boundary tests should request the highest valid label bit and one out-of-range bit from `nf_connlabels_get()`.
- Concurrency tests should stress simultaneous replacements on the same label words and confirm no torn writes.
