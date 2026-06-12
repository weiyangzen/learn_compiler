# Research: sources/linux/net/dsa/tag_none.c

## Purpose
This file implements the no-op DSA tag protocol for switches without hardware tagging support. The file itself warns that new switches should prefer the 802.1Q-based tagger approach.

## Important APIs/Data Structures
- `dsa_user_notag_xmit()` returns the original skb unchanged.
- `none_ops` registers protocol `DSA_TAG_PROTO_NONE` with only an `.xmit` callback and no RX demultiplexing.

## Control Flow
- TX is a direct pass-through.
- There is no receive callback in this file, so receive handling cannot identify a source port from a tag.
- Module registration is via `module_dsa_tag_driver(none_ops)`.

## Dependencies
- Depends only on local `tag.h` and the DSA tag driver registration macros.

## Integration Points
- Provides a tag protocol name `none` to the DSA core for legacy/no-tag switch configurations.
- Because no tag exists, integration relies on external topology constraints rather than per-packet source-port metadata.

## Risks
- No RX source-port metadata means it is unsuitable for general multiport switching.
- The warning indicates this is a legacy compatibility path and should not be extended for new hardware.

## Test/Build Signals
- Build signal is the `DSA_TAG_PROTO_NONE` module alias.
- Runtime smoke tests should verify unchanged TX packets and expected behavior in single-user or otherwise constrained no-tag topologies.
