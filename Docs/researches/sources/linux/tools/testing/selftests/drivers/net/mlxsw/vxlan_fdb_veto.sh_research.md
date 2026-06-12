# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/vxlan_fdb_veto.sh

## Purpose
This selftest verifies that mlxsw vetoes VXLAN FDB entries and link changes it cannot offload, while returning mlxsw-specific extack text.

## Important APIs/Data Structures
`ALL_TESTS` covers FDB create, replace, append, and changelink veto paths. Environment variables configure local/remote IPs, UDP checksum flags, and multicast group.

## Control Flow
Setup creates a bridge, enslaves one switch port, brings up another, creates a nolearning VXLAN device, and enslaves it. Tests attempt invalid multicast MAC entries, explicit-port replacements/appends, and multicast group changes, expecting failure and mlxsw extack text.

## Dependencies
It sources forwarding `lib.sh` and uses bridge FDB and VXLAN `ip link` operations.

## Integration Points
The test targets the interaction between VXLAN core validation, mlxsw offload veto, and userspace extack visibility.

## Risks
The typo-like variable `UDPCSUM_FLAFS` is part of the script contract and is exported. Changes in extack wording can break grep-based checks.

## Test/Build Signals
Signals are rejected invalid commands and stderr containing `mlxsw_spectrum` for veto explanations.
