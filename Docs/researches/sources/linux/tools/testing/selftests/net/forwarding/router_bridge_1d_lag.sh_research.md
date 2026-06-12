# Research: sources/linux/tools/testing/selftests/net/forwarding/router_bridge_1d_lag.sh

## Purpose
This test extends the 802.1D router bridge scenario to LACP team devices. It validates IPv4 and IPv6 routing across VLAN-unaware bridges while LAG slaves and whole LAG devices are deslaved, re-enslaved, or remastered.

## Important APIs/Data Structures
The script uses a long `ALL_TESTS` sequence covering baseline pings, LAG slave removal/readd, LAG remastering, and wait periods. It sets `REQUIRE_TEAMD=yes` and `NUM_NETIFS=8`. Important objects include teams `lag1` through `lag4`, VLAN uppers on host-facing LAGs, bridge devices `br1` and `br2`, and router routes for VLAN 100 and 200 paths.

## Control Flow
Setup creates host and router LAGs, assigns ports, creates VLAN uppers, attaches router LAGs to two 802.1D bridges, and enables forwarding. Test functions mutate individual slave membership or bridge membership, call `config_wait`, then run `ping_ipv4` and `ping_ipv6` through both logical paths.

## Dependencies
It sources `lib.sh` and requires teamd/LACP support. It depends on `team_create`, team slave helpers, bridge operations, VLAN devices, IPv4/IPv6 pings, and forwarding setup helpers from the selftest framework.

## Integration Points
The test integrates team driver LACP state, Linux bridge master state, VLAN uppers, and L3 forwarding. It is a stress case for switchdev or software paths where LAG membership changes must propagate to bridge and router data paths without stale state.

## Risks
LACP convergence and carrier timing are inherently asynchronous, so waits must be long enough for both software and offloaded drivers. Failure cleanup can leave team devices or bridge memberships behind if a mutation fails mid-sequence. The same logical connectivity is checked repeatedly, so a single stale neighbor entry can hide one class of forwarding issue.

## Test/Build Signals
Signals are repeated pass/fail IPv4 and IPv6 pings over VLAN 100 and 200 after each topology mutation. The script is interpreted shell; build coverage comes from kselftest execution with teamd available.
