# Research: sources/linux/net/netfilter/xt_connlimit.c

## Purpose
`xt_connlimit.c` implements the `connlimit` match, limiting concurrent connections per masked source or destination address and conntrack zone.

## Important APIs/Data Structures
It consumes `struct xt_connlimit_info`, including address mask, connection limit, flags, and hidden `data` from `nf_conncount_init()`. Runtime builds a key from IPv4 or IPv6 address plus conntrack zone id and calls `nf_conncount_count_skb()`.

## Control Flow
Runtime obtains conntrack zone if available, chooses source or destination address based on `XT_CONNLIMIT_DADDR`, applies the configured mask, appends zone id, and asks conncount for the current number of live connections. A zero count is treated as allocation/tuple failure and hotdrops the packet. Otherwise it returns whether `connections > limit`, with optional inversion. Checkentry acquires conntrack, initializes conncount private data with a family-specific key length, and stores it in hidden match data. Destroy releases conncount state and conntrack.

## Dependencies
The file depends on x_tables, nf_conntrack, conntrack zones, conntrack tuple/count helpers, and IPv4/IPv6 headers.

## Integration Points
It registers revision-1 `connlimit` for IPv4 and optional IPv6. It integrates with conntrack zones to avoid counting across zone boundaries.

## Risks
The zero-count hotdrop path treats internal failures as packet drops. Key layout differs between IPv4 and IPv6, so key length must match conncount initialization. Rules on untracked traffic fall back to the default zone.

## Test/Build Signals
Build with conntrack count and IPv6 variants. Test source and destination modes, masks, inversion, zones, connection threshold crossing, allocation failure behavior if injectable, and destroy cleanup.
