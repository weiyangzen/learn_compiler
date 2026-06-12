# Research: sources/linux/include/linux/netfilter/nf_conntrack_proto_gre.h

## Purpose
Declares GRE conntrack protocol state and keymap helpers used to track GRE flows, especially helper-created GRE expectations such as PPTP data channels.

## Important APIs/Data Structures
`nf_ct_gre` contains generic GRE stream and non-stream timeout values. `nf_ct_gre_keymap` links a conntrack tuple to an RCU-managed keymap entry. `nf_ct_gre_keymap_add()`, `nf_ct_gre_keymap_destroy()`, and `gre_pkt_to_tuple()` are the exported helper APIs.

## Control Flow
Consumers parse a GRE packet with `gre_pkt_to_tuple()`, add directional key mappings while setting up related flows, and destroy those mappings when the owning conntrack is torn down. This header only declares that flow.

## Dependencies
Includes conntrack tuple definitions and forward-declares `nf_conn`. It relies on list and RCU fields through included kernel networking headers.

## Integration Points
Used by PPTP conntrack and by the GRE protocol tracker to map packets back to expected conntrack tuples. Direction arguments use `enum ip_conntrack_dir`.

## Risks
Keymap entries are RCU-managed; incorrect deletion or lookup lifetime handling can cause stale tuple matching. Tuple extraction must match GRE key semantics exactly or expected data sessions will not associate with the master connection.

## Test/Build Signals
Builds when GRE conntrack support is enabled. Tests should cover keyed and unkeyed GRE packets, PPTP-created expectations, timeout behavior, and conntrack teardown cleanup.
