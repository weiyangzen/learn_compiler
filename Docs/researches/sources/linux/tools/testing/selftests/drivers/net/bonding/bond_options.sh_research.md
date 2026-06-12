# Research: sources/linux/tools/testing/selftests/drivers/net/bonding/bond_options.sh

## Purpose
is the broad bonding option regression suite for active-backup, balance-tlb, and balance-alb modes, covering priority, ARP/NS validation, gratuitous ARP, fail-over MAC, and VLAN-on-bond behavior.

## Important APIs/Data Structures
- Functions/classes: `skip_prio`, `skip_ns`, `active_slave_changed`, `check_active_slave`, `prio_test`, `prio_miimon`, `prio_arp`, `prio_ns`, `prio`, `wait_mii_up`, `arp_validate_test`, `arp_validate_mcast`.
- Declared test cases: `prio`, `arp_validate`, `num_grat_arp`, `fail_over_mac`, `vlan_over_bond`.

## Control Flow
Defines an `ALL_TESTS` list and dispatches via forwarding `lib.sh`; each case resets the shared topology, mutates bond options with `ip link`, waits for active-slave or MII state changes, validates connectivity, and logs per-option results.

## Dependencies
- `source ${lib_dir}/bond_topo_3d1c.sh`
- `ip`
- `tc`
- `jq`

## Integration Points
Integrates with the Linux bonding driver, `tools/testing/selftests/net/forwarding/lib.sh` or `net/lib.sh`, and namespace/veth topologies shared by the bonding suite.

## Risks
These scripts require root privileges, network namespace support, bonding driver features, veth behavior that matches kernel expectations, and careful cleanup; timing-sensitive failover checks can be flaky on slow or overloaded systems. Additional local risks: timing waits may hide races or create flakes; cleanup traps must stay correct to avoid leaked namespaces/devices; JSON output parsing is sensitive to iproute2/kernel field changes.

## Test/Build Signals
Runtime signal is shell kselftest output from `log_test`, `check_err`, `ksft_*`, or module load status; many scripts must be run as root under the kselftest harness. The file has explicit skip paths for unavailable features. Its `ALL_TESTS` list is the primary runtime dispatch surface.
