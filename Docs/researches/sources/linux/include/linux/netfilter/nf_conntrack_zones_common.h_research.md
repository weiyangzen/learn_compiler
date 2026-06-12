# Research: sources/linux/include/linux/netfilter/nf_conntrack_zones_common.h

## Purpose
Defines common conntrack zone constants and the compact `nf_conntrack_zone` structure used to partition conntrack state.

## Important APIs/Data Structures
`NF_CT_DEFAULT_ZONE_ID` is zone 0. Direction masks include original, reply, and default both-direction values. `NF_CT_FLAG_MARK` names a zone flag. `nf_conntrack_zone` stores a 16-bit zone ID, flags, and applicable directions. `nf_ct_zone_dflt` is the default zone instance.

## Control Flow
Conntrack lookups and allocations compare or assign zone fields before tuple matching, allowing otherwise identical tuples to exist in separate zones. This header contains no runtime logic.

## Dependencies
Includes UAPI tuple direction constants for `IP_CT_DIR_ORIGINAL` and `IP_CT_DIR_REPLY`.

## Integration Points
Used by conntrack core, netfilter rules that assign zones, and userspace interfaces exposing zone-aware conntrack state.

## Risks
Mismatched direction masks can make zone policy asymmetric. Zone ID width is fixed at 16 bits, so callers must validate user input and avoid truncation.

## Test/Build Signals
Builds with conntrack. Tests should cover default zone behavior, per-direction zones, duplicate tuples in different zones, and rules that set zone marks.
