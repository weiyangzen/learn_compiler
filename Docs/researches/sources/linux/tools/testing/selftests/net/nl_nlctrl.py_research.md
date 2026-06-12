# Research: sources/linux/tools/testing/selftests/net/nl_nlctrl.py

## Purpose
This Python kselftest validates generic netlink controller (`nlctrl`) family discovery and policy dump behavior. It verifies family operation metadata and policy resolution for split-op and full-op families.

## Important APIs/Data Structures
The script uses `NlctrlFamily`, `NetdevFamily`, `EthtoolFamily`, and kselftest assertions from `lib.py`. Test functions are `getfamily_do`, `getfamily_dump`, `getpolicy_dump`, and `getpolicy_by_op`.

## Control Flow
`getfamily_do()` queries the `netdev` family by name, rekeys operation data by command id, and checks capabilities for selected operations, including do/dump/admin flags and absence of notification-only commands. `getfamily_dump()` confirms family dump includes `nlctrl` and `netdev`. `getpolicy_dump()` checks netdev split policies and ethtool full-op policies. `getpolicy_by_op()` verifies policy attributes are resolved to names rather than fallback `attr-N` labels.

## Dependencies
Runtime requires Python 3, local YNL/kselftest `lib.py`, generic netlink controller support, and available `netdev` and `ethtool` generic netlink families.

## Integration Points
The test exercises the generic netlink controller interface used by YNL tooling to discover families, operations, and policies. It indirectly validates schema/name resolution in the local Python wrappers.

## Risks
The test assumes specific netdev command ids such as `dev-get`, `qstats-get`, and `napi-set`. Kernel API changes that legitimately renumber or alter operation capabilities would require test updates.

## Test/Build Signals
`ksft_run()` and `ksft_exit()` provide kselftest output and aggregate status. Failures identify missing families, incorrect operation flags, missing policies, or unresolved attribute names.
