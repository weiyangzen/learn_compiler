# Research: sources/linux/include/linux/netfilter/ipset/ip_set_hash.h

## Purpose
`ip_set_hash.h` provides default sizing constants for hash-backed ipset implementations and imports the hash ipset UAPI definitions.

## Important APIs/Data Structures
- `IPSET_DEFAULT_HASHSIZE` defaults hash tables to 1024 buckets.
- `IPSET_MIMINAL_HASHSIZE` sets the minimum hash size at 64.
- `IPSET_DEFAULT_MAXELEM` defaults maximum elements to 65536.
- `IPSET_DEFAULT_PROBES` and `IPSET_DEFAULT_RESIZE` provide default probing and resize policy values.

## Control Flow
There are no functions. Hash set creation code uses these constants when netlink create attributes omit explicit sizing or tuning parameters.

## Dependencies
The header depends directly on `uapi/linux/netfilter/ipset/ip_set_hash.h`, which defines user-visible hash set attributes. Concrete hash set modules combine this file with `ip_set.h`.

## Integration Points
Hash-based ipset modules use these defaults during set creation and resize policy selection. They affect memory footprint, lookup behavior, and when a set reports full or attempts resize through the `ip_set_type_variant.resize` callback.

## Risks
Changing defaults affects performance and memory use globally for hash ipsets. The misspelled `IPSET_MIMINAL_HASHSIZE` is part of the internal header contract and should not be casually renamed. Probe and resize defaults must remain consistent with concrete hash implementation assumptions.

## Test/Build Signals
Build hash ipset modules and run create tests with omitted sizing attributes, explicit below-minimum sizes, maxelem defaults, resize-on-add paths, and lookup performance sanity tests under high load.
