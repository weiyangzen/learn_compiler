# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/qos_dscp_bridge.sh

## Purpose
Tests DSCP-to-priority classification and DSCP rewrite across a bridged mlxsw path.

## Important APIs and Data Structures
Defines H1/H2 with clsact capture filters, bridge `br1`, DCB APP DSCP maps `10:0..17:7` on `swp1` and `20:0..27:7` on `swp2`, and helper `dscp_ping_test` that compares capture stats.

## Control Flow
Setup creates hosts, DSCP capture filters, and a VLAN-aware bridge. For each priority, the test sends ICMP with DSCP `prio+10`, expects forwarded packets at H2 with DSCP `prio+20`, and expects ICMP replies back at H1 with the original DSCP mapping.

## Dependencies
Sources `lib.sh`; depends on `dscp_capture_install`, `dscp_fetch_stats`, `dcb app`, `ping`, VRFs, and bridge setup.

## Integration Points
Integrates DCB DSCP APP maps with mlxsw bridge forwarding and packet rewrite behavior.

## Risks
ICMP echo replies inherit DSCP from requests, so host stack behavior matters. Capture stats must be isolated; unrelated ICMP can affect counts. DSCP values are shifted by two bits and must remain aligned with APP map entries.

## Test/Build Signals
Passes when exactly ten packets are captured for expected DSCP buckets and zero for others for all eight priorities. Requires four interfaces.
