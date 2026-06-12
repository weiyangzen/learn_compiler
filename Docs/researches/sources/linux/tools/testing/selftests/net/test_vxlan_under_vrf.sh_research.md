# Research: sources/linux/tools/testing/selftests/net/test_vxlan_under_vrf.sh

## Purpose

`test_vxlan_under_vrf.sh` validates that VXLAN underlay traffic works when the physical underlay interface is moved from the default routing table into a non-default VRF. It models two hypervisors, each with a VM namespace connected through a bridge and VXLAN tunnel, then checks VM connectivity before and after enslaving the underlay interface to a VRF.

## Important APIs/Data Structures

- Namespace arrays `hv[1..2]` and `vm[1..2]` map logical hypervisor/VM IDs to names created by `setup_ns`.
- `setup-hv-networking` creates each hypervisor namespace, underlay `veth0`, `vrf-underlay`, bridge `br0`, and `vxlan0`.
- `setup-vm` creates a VM veth pair, attaches the hypervisor side to `br0`, sets deterministic VM MAC addresses, and configures VM IPv4 addresses.
- Kernel APIs exercised include `ip link add ... type vrf table 1`, `ip link set ... vrf`, `ip link add ... type vxlan id 10 local ... dev veth0`, bridge FDB flood entries, and namespace-local `ping`.

## Control Flow

The script starts with a cleanup pass, supports a `clean` argument to delete prior state, and installs an exit trap. It creates two hypervisor and two VM namespaces, builds an underlay veth pair between hypervisors, configures VXLAN devices bridged to VM tap interfaces, and verifies direct hypervisor underlay connectivity.

It then creates VM namespaces, connects each VM to its hypervisor bridge, adds VXLAN all-zero FDB entries so unknown traffic can reach the remote VTEP, and confirms VM-to-VM ping over VXLAN while the underlay interface is in the default VRF. Finally, it enslaves each hypervisor `veth0` to `vrf-underlay`, cycles the VXLAN link down/up, and confirms the same VM ping still succeeds.

## Dependencies

The script sources `lib.sh` and runs under `set -e`, so any unexpected command failure aborts the test. It requires root privileges, namespace support, VRF kernel support, bridge and VXLAN support, `ip`, `bridge`, and `ping`.

## Integration Points

This is a focused integration test for VXLAN device route resolution when its bound underlay device belongs to a VRF. It touches rtnetlink VRF operations, bridge forwarding, VXLAN FDB lookup, and ordinary IPv4 routing inside isolated namespaces.

## Risks

Because `set -e` is active, the script fails fast without detailed per-step kselftest accounting. The explicit down/up cycle after VRF membership changes is part of the tested workflow; behavior without cycling the VXLAN device is not covered. The topology is IPv4-only for VM and underlay addresses, so it does not validate IPv6 VRF underlay behavior.

## Test/Build Signals

The test prints three status lines: hypervisor connectivity, VM connectivity with default VRF underlay, and VM connectivity with VRF underlay. Any failed ping exits nonzero. There is no compilation step.
