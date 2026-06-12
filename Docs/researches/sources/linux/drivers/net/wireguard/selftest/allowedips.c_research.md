# Research: sources/linux/drivers/net/wireguard/selftest/allowedips.c

## Purpose
This DEBUG-only selftest validates the WireGuard allowed-IP trie behavior used for peer routing and source validation.

## Important APIs/Data Structures
- `wg_allowedips_selftest()` is the exported test entry point used during module initialization in DEBUG builds.
- The file builds test peers and allowed-IP entries, then exercises IPv4/IPv6 insert, lookup, removal, randomized trie behavior, and edge CIDR cases.
- Test helper macros/functions compare expected peers and prefixes against lookup results.

## Control Flow
When DEBUG module initialization runs, this selftest initializes temporary allowed-IP structures, inserts/removes many prefixes, checks deterministic examples, runs randomized operations, and returns false on the first detected mismatch. Successful completion allows module loading to continue.

## Dependencies
It depends on the allowed-IP implementation and peer-like test objects, plus kernel random helpers, byte-order/IP address types, and DEBUG build inclusion.

## Integration Points
- Called from `main.c` only when `DEBUG` is enabled.
- Protects assumptions used by `device.c` transmit peer selection, `receive.c` source validation, and `netlink.c` allowed-IP configuration.

## Risks
- Selftests are compiled only for DEBUG, so normal builds do not run them.
- Randomized coverage is useful but not exhaustive; deterministic cases must cover boundary prefixes and removals.
- Test helper peer objects must remain compatible with the allowed-IP code's expectations.

## Test/Build Signals
- A DEBUG module load fails if this function returns false.
- Passing output is silent except normal module load; failures abort initialization through `main.c`.
