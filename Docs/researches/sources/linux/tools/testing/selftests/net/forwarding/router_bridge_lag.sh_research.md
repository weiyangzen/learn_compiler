# Research: sources/linux/tools/testing/selftests/net/forwarding/router_bridge_lag.sh

## Purpose
This selftest validates routing through a VLAN-aware bridge when both host and router attachments are LACP team devices. It focuses on PVID/VLAN-aware bridge forwarding while LAG slaves and LAG masters are reconfigured.

## Important APIs/Data Structures
The script requires `teamd`, uses `NUM_NETIFS=8`, and defines team devices `lag1` through `lag4`. Important routines include host/router creation, `config_remaster_lag2`, `config_remaster_lag3`, `config_deslave_*`, `config_enslave_*`, `config_wait`, and IPv4/IPv6 ping tests. The main bridge object is `br1` with `vlan_filtering 1`.

## Control Flow
Setup creates LAGs for both endpoints and router sides, builds a VLAN-aware bridge over router LAG members, and enables forwarding. The test sequence mutates slave membership and bridge masters for router-side LAGs, waits for the topology to settle, then verifies reachability from the host LAG to the routed peer.

## Dependencies
It sources forwarding `lib.sh` through `lib_dir`, requires teamd/LACP, and uses `ip`, `bridge`, and ping utilities. The script assumes eight physical or virtual netifs supplied by the forwarding harness.

## Integration Points
This file connects LAG membership notifications with bridge VLAN filtering and routed bridge self-interface behavior. It is relevant for software bridge operation and switchdev drivers that offload LAG-in-bridge router use cases.

## Risks
Team/LACP convergence delays can cause false negatives if `config_wait` is not sufficient. Bridge VLAN self or port membership may be lost during LAG remastering on some implementations. Because mutation functions are intentionally disruptive, cleanup order is important for avoiding leftover team devices.

## Test/Build Signals
The key signals are successful `ping_test` and `ping6_test` after each LAG/bridge mutation. It has no build step; the kselftest pass/fail is the shell exit status.
