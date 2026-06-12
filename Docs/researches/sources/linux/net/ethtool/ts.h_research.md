# Research: sources/linux/net/ethtool/ts.h

## Purpose
Provides shared timestamping netlink declarations for ethtool timestamp info and timestamp configuration code.

## Important APIs/Data Structures
- `ethnl_ts_hwtst_prov_policy` validates nested hardware timestamp provider descriptors.
- `ts_parse_hwtst_provider()` is declared for shared parsing of provider index and qualifier.
- The policy accepts `ETHTOOL_A_TS_HWTSTAMP_PROVIDER_INDEX` as `NLA_U32` and bounds the qualifier below `HWTSTAMP_PROVIDER_QUALIFIER_CNT`.

## Control Flow
The header has no runtime control flow. It centralizes a reusable nested policy and parser declaration so `tsinfo.c` and `tsconfig.c` agree on provider descriptor encoding.

## Dependencies
- Includes `netlink.h` for netlink policy definitions and ethtool netlink constants.
- Depends on timestamp provider constants and `struct hwtstamp_provider_desc` supplied by included kernel headers through the ethtool timestamping code.

## Integration Points
- `tsinfo.c` implements `ts_parse_hwtst_provider()`.
- `tsconfig.c` consumes both the policy and parser while changing selected hardware timestamp provider.

## Risks
- The static policy lives in a header, so each includer gets its own internal copy; this is intentional but should remain small.
- Parser and policy must remain synchronized with uapi timestamp provider attributes.

## Test/Build Signals
- Build catches policy/constant drift in both timestamping users.
- No standalone tests exist for this header.
