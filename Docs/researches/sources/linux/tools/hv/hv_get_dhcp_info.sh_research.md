# Research: sources/linux/tools/hv/hv_get_dhcp_info.sh

## Purpose

`hv_get_dhcp_info.sh` is a distro-example helper used by the KVP daemon to report whether DHCP is enabled on a named interface.

## Important APIs and Data Structures

- Input is the interface name in `$1`.
- It checks `/etc/sysconfig/network-scripts/ifcfg-$1` for the string `dhcp`.
- Output is exactly `Enabled` or `Disabled` on stdout.

## Control Flow

The script builds the ifcfg path, greps for `dhcp` while suppressing errors, and prints `Enabled` when grep returns nonempty output; otherwise it prints `Disabled`.

## Dependencies

It depends on bash, grep, and RHEL-style network-scripts configuration files.

## Integration Points

`hv_kvp_daemon` invokes the installed helper to gather DHCP information without embedding distro-specific network configuration logic.

## Risks

The grep is broad and case-sensitive, so comments or unrelated values containing `dhcp` can produce false positives, while uppercase variants can be missed. The interface argument is unquoted in path construction and grep invocation.

## Test and Build Signals

There is no build step. A test with an ifcfg file containing `BOOTPROTO=dhcp` should print `Enabled`; missing or non-DHCP files should print `Disabled`.
