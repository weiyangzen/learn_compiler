# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/sharedbuffer.sh

## Purpose
This selftest validates mlxsw shared-buffer occupancy reporting for physical ingress pools, CPU egress pools, ingress traffic classes, and CPU egress traffic classes for IP and ARP packets.

## Important APIs/Data Structures
The test list contains `port_pool_test`, `port_tc_ip_test`, and `port_tc_arp_test`. Constants define expected pool and TC IDs, including ingress pool `0`, CPU egress pool `10`, and TC indices for IP and ARP. Helpers query devlink occupancy JSON via `sb_occ_pool_check`, `sb_occ_itc_check`, and `sb_occ_etc_check`.

## Control Flow
Setup initializes two ports, records MACs and devlink port IDs, and adds egress drop filters so each generated packet is isolated. Each test clears max occupancy, sends one packet with `$MZ`, snapshots occupancy, then checks the expected max value against the devlink cell size.

## Dependencies
It sources forwarding `lib.sh`, `devlink_lib.sh`, and `mlxsw_lib.sh`. Runtime dependencies include devlink shared-buffer occupancy support, `jq`, tc clsact filters, and mausezahn.

## Integration Points
The script ties tc packet isolation to devlink occupancy snapshots, allowing packet-level traffic to verify driver accounting.

## Risks
Unexpected background traffic can alter occupancy. The expected value assumes one cell of occupancy, so cell-size reporting and packet isolation are critical.

## Test/Build Signals
Signals are exact max occupancy matches for the physical ingress pool, CPU egress pool, physical ingress TC, and CPU egress TC after each generated packet.
