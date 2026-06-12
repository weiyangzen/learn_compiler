# Research: sources/linux/net/ipv6/proc.c

## Purpose
This file implements IPv6 procfs reporting for socket usage and SNMP-style protocol counters. It creates namespace-level `/proc/net/sockstat6`, `/proc/net/snmp6`, and per-device `/proc/net/dev_snmp6` entries.

## Important APIs/Data Structures
The main output helpers are `sockstat6_seq_show()`, `snmp6_seq_show()`, and `snmp6_dev_seq_show()`. Counter name tables include `snmp6_ipstats_list`, `snmp6_icmp6_list`, and `snmp6_udp6_list`. Exported device hooks are `snmp6_register_dev()` and `snmp6_unregister_dev()`.

## Control Flow
Per namespace init creates `sockstat6`, `snmp6`, and the `dev_snmp6` directory, unwinding earlier entries on failure. `sockstat6_seq_show()` reports in-use TCP6/UDP6/RAW6 sockets and fragment queue count/memory. `snmp6_seq_show()` emits per-net IPv6, ICMPv6, ICMPv6 message, and UDPv6 counters. Device registration creates a proc file named after the netdevice under `dev_snmp6`; device unregister removes it. Namespace exit removes all namespace proc entries.

## Dependencies
It depends on procfs, seq_file, pernet operations, per-CPU SNMP counter helpers, socket protocol in-use counters, IPv6 fragment queue state, and inet6 device statistics.

## Integration Points
`ipv6_misc_proc_init()` and `ipv6_misc_proc_exit()` register/unregister the pernet proc setup. IPv6 address/device lifecycle code calls `snmp6_register_dev()` and `snmp6_unregister_dev()` for per-device SNMP files.

## Risks
Proc creation failure must unwind in the reverse order. Device proc registration requires `idev->dev` and an existing namespace `dev_snmp6` directory. The ICMPv6 message reporting emits both deprecated named counters and numbered nonzero counters, so counter duplication is intentional for compatibility.

## Test/Build Signals
Signals include presence and readability of `/proc/net/sockstat6`, `/proc/net/snmp6`, and `/proc/net/dev_snmp6/<ifname>`, correct counter increments for IPv6/ICMPv6/UDPv6 traffic, per-device file cleanup on device removal, and namespace proc cleanup.
