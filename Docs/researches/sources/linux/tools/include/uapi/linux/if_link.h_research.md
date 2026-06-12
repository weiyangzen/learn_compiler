# Research: sources/linux/tools/include/uapi/linux/if_link.h

## Purpose

`if_link.h` defines rtnetlink link attributes and many network device configuration sub-ABIs. It covers link statistics, interface attributes, address-family-specific payloads, bridge and bridge-port attributes, and numerous device-kind-specific netlink attribute namespaces.

## Important APIs and Data Structures

Important structures include `rtnl_link_stats`, `rtnl_link_stats64`, `rtnl_hw_stats64`, `rtnl_link_ifmap`, `ifla_bridge_id`, and many small device-specific payload structs later in the header. Central enums include `IFLA_*`, `IFLA_INET*`, `IFLA_INET6*`, bridge `IFLA_BR_*`, bridge port `IFLA_BRPORT_*`, and nested namespaces for XDP, VLAN, VXLAN, MACVLAN, IPVLAN, bond, VF, GSO/GRO, and other link kinds.

## Control Flow

Rtnetlink link messages carry an interface message followed by nested attributes. Consumers parse top-level `IFLA_*` attributes, then descend into nested `IFLA_LINKINFO`, `IFLA_AF_SPEC`, bridge, XDP, or device-kind attribute blocks according to the link type and address family.

## Dependencies

The header includes `<linux/types.h>` and `<linux/netlink.h>`. Compatibility macros use netlink alignment helpers and `struct ifinfomsg` from surrounding rtnetlink users.

## Integration Points

This is a major contract for `ip link`, network managers, statistics collectors, bridge tooling, virtual interface creation, SR-IOV VF management, XDP attachment, and namespace migration.

## Risks

The ABI is broad and highly nested. Some attributes are read-only, some are aliases, and some values have units such as `USER_HZ`. Statistics fields have precise semantics that differ between hardware and software devices.

## Test and Build Signals

Signals include link dump/change tests, 32-bit and 64-bit statistics validation, bridge option round trips, nested attribute policy checks, and per-link-kind creation/configuration tests.
