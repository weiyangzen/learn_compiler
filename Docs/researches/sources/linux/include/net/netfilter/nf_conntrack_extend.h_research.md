# Research: sources/linux/include/net/netfilter/nf_conntrack_extend.h

## Purpose
This header defines the extensible storage area attached to conntrack objects.

## Important APIs and Data Structures
`enum nf_ct_ext_id` assigns IDs for helper, NAT, accounting, ecache, zones, timeout, labels, timestamp, sequence adjustment, synproxy, act_ct, and mcast sync extensions. `struct nf_ct_ext` stores a length, per-extension offsets, and data. Helpers test existence, find extension data, add extensions, and bump the global extension generation ID.

## Control Flow
Conntrack allocation starts with no optional extensions. Feature code calls `nf_ct_ext_add()` before confirmation or while safe to grow the extension area, then retrieves data by ID through `nf_ct_ext_find()`. Generation bumps invalidate assumptions when extension layout changes.

## Dependencies
It depends on conntrack object layout, allocation flags, atomic generation counters, and all optional extension users.

## Integration Points
It is the shared storage mechanism for most conntrack add-on features: helpers, NAT, accounting, labels, timestamping, timeout policies, sequence adjustment, synproxy, TC ct, and multicast sync.

## Risks
Extension offsets and length must remain consistent after realloc/growth. Callers must handle missing extensions and avoid adding extensions after object state makes resizing unsafe.

## Test and Build Signals
Build signals include combinations of conntrack extension users. Runtime signals include extensions found only when added, no memory corruption during extension growth, and generation ID changes when layouts are invalidated.
