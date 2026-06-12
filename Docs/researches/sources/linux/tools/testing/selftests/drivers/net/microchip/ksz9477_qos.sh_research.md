# Research: sources/linux/tools/testing/selftests/drivers/net/microchip/ksz9477_qos.sh

## Purpose
This shell selftest validates QoS classification on Microchip KSZ switches. It checks default port priority, apptrust source ordering between DSCP and VLAN PCP, and the global DSCP-to-priority map as observed through high-priority RX/TX counters.

## Important APIs and Data Structures
The script uses four interfaces from the forwarding harness: two hosts and two switch ports. It relies on `dcb apptrust`, `dcb app default-prio`, and `dcb app dscp-prio`; packet generation with mausezahn; JSON parsing with `jq`; and ethtool stats `rx_hi` and `tx_hi`. `run_test()` is the central evaluator that computes expected internal priorities and counter deltas.

## Control Flow
Setup creates a bridge over the two switch ports, disables IPv6 on test ports, and records host MAC addresses. `test_port_default()` iterates default priorities 0 through 7. `test_port_apptrust()` verifies supported apptrust orderings and then sends DSCP/PCP combinations to validate priority-source selection. `test_global_dscp_map()` iterates all 64 DSCP values across all 8 priorities and verifies map updates are global across switch ports.

## Dependencies
The test requires the generic forwarding shell harness, `dcb`, `jq`, mausezahn, ethtool stats support, four stable interfaces supplied by `NETIFS`, and a KSZ switch driver exposing the expected high-priority counters.

## Integration Points
It exercises DCB app configuration, bridge forwarding over switch ports, switch QoS classification, ethtool statistics, and forwarding harness setup/cleanup.

## Risks
Counter interpretation is KSZ-specific: high priority is inferred from byte counters and adjusted for Ethernet FCS length. The global DSCP map test is large and can be slow. Any background traffic on the switch ports can perturb packet/byte deltas despite avoiding IP configuration on host ports.

## Test and Build Signals
Each subtest logs through `log_test`; final shell exit uses `$EXIT_STATUS`. Success means expected packet counts and high-priority byte counters match each priority scenario and original DCB settings are restored.
