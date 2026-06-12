# Research: sources/linux/net/openvswitch/Kconfig

## Purpose
This Kconfig file defines Open vSwitch datapath configuration symbols and optional tunnel vport support. It controls whether the in-kernel OVS fast path and GRE, VXLAN, and Geneve tunnel integrations are compiled.

## Important APIs and Data Structures
- `OPENVSWITCH` is the main tristate symbol for the OVS kernel datapath.
- `OPENVSWITCH_GRE`, `OPENVSWITCH_VXLAN`, and `OPENVSWITCH_GENEVE` are optional tunnel support symbols that depend on `OPENVSWITCH` and their respective kernel tunnel stacks.
- The main symbol selects `MPLS`, `NET_CRC32C`, `NET_MPLS_GSO`, `DST_CACHE`, `NET_NSH`, and conditional OVS conntrack/NAT support.

## Control Flow
Configuration starts with `OPENVSWITCH`. If enabled, it allows the Makefile to build `openvswitch.o` and selects required helper subsystems. Optional tunnel symbols default to `OPENVSWITCH` when their dependencies are present, adding tunnel-specific vport objects through the Makefile.

## Dependencies
`OPENVSWITCH` depends on `INET`, compatible netfilter conntrack/NAT/conncount combinations, and optional `PSAMPLE` availability. GRE, VXLAN, and Geneve options depend on their respective networking subsystems. OVS selects NSH support, which connects to the listed `net/nsh` files.

## Integration Points
This file gates the build described in `sources/linux/net/openvswitch/Makefile`. Its selected symbols shape which code paths in `actions.c`, `conntrack.c`, and datapath families are compiled, especially conntrack, NAT, PSAMPLE, NSH, MPLS, and tunnel vport support.

## Risks
The dependency expression for conntrack-related features is deliberately broad and must stay aligned with optional code guarded by `CONFIG_NF_CONNTRACK`, `CONFIG_NF_NAT`, and `CONFIG_NETFILTER_CONNCOUNT`. Selecting `NET_NSH` means OVS builds pull in NSH even if users only need non-NSH features.

## Test and Build Signals
Build signals include successful configurations for `OPENVSWITCH=y`, `OPENVSWITCH=m`, and disabled optional tunnel symbols. Important matrix points are builds with and without conntrack, NAT, conncount, PSAMPLE, and each tunnel backend.
