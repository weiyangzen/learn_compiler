# Research: sources/linux/net/netfilter/nf_conntrack_extend.c

## Purpose
`nf_conntrack_extend.c` implements dynamic extension storage for `struct nf_conn`. It lets conntrack entries carry optional helper, NAT, sequence adjustment, accounting, event cache, timestamp, timeout, labels, synproxy, and act_ct metadata without bloating every entry by default.

## Important APIs/Data Structures
`nf_ct_ext_type_len[]` maps extension IDs to their concrete structure sizes under the active configuration. `struct nf_ct_ext` stores offsets, total length, and a generation ID. `nf_conntrack_ext_genid` invalidates extension pointers when modules or extension users disappear.

Exported APIs are `nf_ct_ext_add()`, `__nf_ct_ext_find()`, and `nf_ct_ext_bump_genid()`.

## Control Flow
`nf_ct_ext_add()` verifies the conntrack is unconfirmed, computes an aligned offset after existing extension data, reallocates or allocates at least `NF_CT_EXT_PREALLOC` bytes, initializes offsets and generation on first allocation, zeroes the newly added area, stores the updated pointer on `ct->ext`, and returns the extension address.

`__nf_ct_ext_find()` checks that the requested extension exists and that the extension block generation is current, unless gen_id has been set to zero for confirmed entries. `nf_ct_ext_bump_genid()` increments the global generation, wraps away from `UINT_MAX`, and sleeps for one second to let stale users drain.

## Dependencies
The file depends on extension type definitions from helper, accounting, seqadj, ecache, zones, timestamp, timeout, labels, synproxy, act_ct, and NAT headers. It also depends on kernel allocation, alignment, atomics, and sleep primitives.

## Integration Points
Conntrack core and helpers call `nf_ct_ext_add()` before an entry is confirmed. Confirmed entries are made generation-insensitive by conntrack core after insertion. Module teardown and cleanup paths call `nf_ct_ext_bump_genid()` to prevent unconfirmed skbs from later inserting entries with stale extension pointers.

## Risks
Extensions must only be added to unconfirmed conntracks; reallocating confirmed entries would race with lockless readers. All extensions must fit in the u8 offset/length storage, enforced by `BUILD_BUG_ON(total_extension_size() > 255)`. Generation handling is subtle: unconfirmed entries with old extension pointers must be rejected, while confirmed table entries remain discoverable during cleanup iteration.

## Test/Build Signals
Build signals include configuration combinations for all extension IDs and the `NF_CT_EXT_NUM` size guard. Runtime tests should cover adding multiple extensions, duplicate-add rejection, generation bump invalidation, confirmed-entry lookup behavior, allocation failure handling, and module teardown with queued unconfirmed skbs.
