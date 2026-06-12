# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/port_range_occ.sh

## Purpose
Tests that mlxsw shares port range registers across equivalent flower matches differing only by IPv4/IPv6 and TCP/UDP protocol.

## Important APIs and Data Structures
Uses `port_range_occ_get` wrapping `devlink_resource_occ_get port_range_registers`. The single test adds four tc flower filters with identical source and destination port ranges and observes resource occupancy.

## Control Flow
Setup prepares a host and switch port with clsact. The test records baseline occupancy, adds an IPv4 UDP filter and expects +2 registers, adds IPv4 TCP and IPv6 UDP/TCP filters and expects no further increase, deletes three filters and still expects +2, then deletes the last and expects baseline.

## Dependencies
Sources `lib.sh` and `devlink_lib.sh`; uses `tc filter`, `devlink_resource_occ_get`, VRF helpers, and flower port range syntax.

## Integration Points
Validates mlxsw ACL port range register deduplication and devlink resource accounting.

## Risks
Resource counts can be disturbed by concurrent tests on the same device. Filter deletion order matters for reference-count behavior. Requires hardware offload of flower port ranges.

## Test/Build Signals
Pass signals are exact occupancy deltas at each stage and final baseline restoration. Requires two interfaces.
