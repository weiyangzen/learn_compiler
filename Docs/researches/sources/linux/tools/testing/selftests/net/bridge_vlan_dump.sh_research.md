# Research: sources/linux/tools/testing/selftests/net/bridge_vlan_dump.sh

## Purpose
This script verifies bridge VLAN dump range grouping. It ensures consecutive VLANs are grouped only when relevant per-VLAN options match, and remain separate when options differ.

## Important APIs/Data Structures
The script defines `ALL_TESTS` for `vlan_range_neigh_suppress`, `vlan_range_mcast_max_groups`, `vlan_range_mcast_n_groups`, and `vlan_range_mcast_enabled`. It uses namespace `NS`, bridge `br0`, port `dummy0`, and helpers from `lib.sh`.

## Control Flow
Setup creates a namespace, bridge with VLAN filtering and multicast VLAN snooping, and a dummy port enslaved to the bridge. Each test adds VLANs 10 and 11, applies differing option values, checks `bridge -d vlan show` does not contain range `10-11` and does contain individual entries, then aligns option values and checks that range grouping appears.

## Dependencies
It requires root, `bridge` command support for per-VLAN options including `neigh_suppress`, dummy devices, bridge VLAN filtering, multicast database operations, and sourced shell helpers.

## Integration Points
The top-level net Makefile lists this shell test. It validates userspace-visible bridge VLAN dump formatting driven by kernel VLAN option equality.

## Risks
The checks parse human-readable `bridge` output with grep, making them sensitive to formatting changes. Old iproute2 is skipped based on help text.

## Test/Build Signals
Pass means each `log_test` executes and final `EXIT_STATUS` is zero. Failures indicate incorrect range grouping or output format changes.
