# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/qos_max_descriptors.sh

## Purpose
Tests that mlxsw can queue a high percentage of maximum egress descriptors without descriptor-pool drops.

## Important APIs and Data Structures
Uses `mlxsw_lib.sh` for `mlxsw_only_on_spectrum 2+` and `mlxsw_max_descriptors_get`. It configures VLAN 111, ingress/egress pools, ETS qdiscs, a 1 Mbit shaper, and computes descriptor usage from `tc_transmit_queue_tc_1` divided by devlink cell size.

## Control Flow
Setup enlarges relevant devlink pools and thresholds, creates a bridged VLAN path, maps priority 1, and shapes egress. `max_descriptors` sends many 30-byte packets, waits for congestion, ensures no `tc_no_buffer_discard_uc_tc_1` drops, and checks that at least 85% of the revision-specific descriptor maximum is used.

## Dependencies
Sources `lib.sh`, `devlink_lib.sh`, and `mlxsw_lib.sh`; uses devlink pool helpers, DCB buffer, tc ETS/TBF, mausezahn packet-size traffic helpers, ethtool stats, and `bc`.

## Integration Points
Integrates firmware descriptor-pool limits, mlxsw buffer configuration, and Spectrum revision capacity data.

## Risks
Skipped/xfail on Spectrum-1 due to shaper granularity. Descriptor expectations are hard-coded per revision. Traffic and congestion timing can be sensitive, and a long shaped queue may take time to drain.

## Test/Build Signals
Pass is no egress no-buffer drops and descriptor usage above 85%. Requires four interfaces, Spectrum-2 or newer, and QoS offload support.
