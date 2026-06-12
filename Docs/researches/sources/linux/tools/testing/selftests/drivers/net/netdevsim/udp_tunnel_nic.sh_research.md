# Research: sources/linux/tools/testing/selftests/drivers/net/netdevsim/udp_tunnel_nic.sh

## Purpose
This comprehensive shell test validates UDP tunnel port offload behavior for netdevsim. It covers VxLAN, Geneve, VxLAN-GPE, IPv4/IPv6 filtering, table overflow and replacement, module unload/reload, feature toggles, reset notifications, shared tables, static IANA ports, and injected errors.

## Important APIs/data structures
Globals include `VNI_GEN`, `NSIM_ID`, `NSIM_DEV_SYS`, `NSIM_DEV_DFS`, `NSIM_NETDEV`, `HAS_ETHTOOL`, `STATIC_ENTRIES`, and expected arrays `exp0`/`exp1`. Helpers include `new_vxlan`, `new_geneve`, `del_dev`, `mke`, `pre`, `pre_ethtool`, `check_table`, `check_tables`, and overflow builders.

## Control flow
The script loads netdevsim, creates simulated devices/ports, creates tunnel netdevs, and after each operation checks debugfs `udp_ports/table0` and `table1` against expected encoded values. It repeats scenarios for base ports, open-only ports, sync-all behavior, destroy paths, IPv4-only mode, failure injection, feature off/on, reset notifications, shared port tables, and static VXLAN entries.

## Dependencies
It requires `ip` tunnel support, `vxlan`, `geneve`, `udp_tunnel` modules, `netdevsim`, debugfs, `udevadm`, and optionally ethtool `--show-tunnels` for additional validation.

## Integration points
The test binds Linux tunnel device creation and netdev feature flags to NIC UDP tunnel port tables exposed by netdevsim debugfs and ethtool tunnel reporting.

## Risks
The script has extensive mutable global state and expected arrays; missed cleanup can affect later scenarios. It uses retry polling for workqueue-driven updates, but timing can still matter.

## Test/build signals
It increments case/error counters, prints `PASSED all N checks` or `FAILED X/N checks`, and exits via `EXIT_STATUS`.
