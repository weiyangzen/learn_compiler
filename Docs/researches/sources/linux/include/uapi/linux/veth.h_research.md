# Research: sources/linux/include/uapi/linux/veth.h

## Purpose
`veth.h` defines the small UAPI attribute namespace for veth netlink information. It primarily identifies the peer endpoint attribute used when creating or describing a virtual Ethernet pair.

## Important APIs/Data Structures
The anonymous enum defines `VETH_INFO_UNSPEC`, `VETH_INFO_PEER`, and `__VETH_INFO_MAX`, with `VETH_INFO_MAX` defined as `__VETH_INFO_MAX - 1`. There are no structs in this header.

## Control Flow
The header has no executable flow. Runtime behavior is netlink attribute driven: userspace supplies or receives `VETH_INFO_PEER` in a nested attribute payload, and the networking stack interprets it as the peer device description.

## Dependencies
There are no include dependencies. The definitions depend semantically on rtnetlink/link-info encoding used by the veth driver and iproute-style tooling.

## Integration Points
The constants integrate with veth creation and configuration through rtnetlink. Tools that create network namespaces and virtual Ethernet pairs use this attribute namespace when specifying peer link properties.

## Risks
The risk is attribute-number stability. `VETH_INFO_PEER` must remain the peer attribute, and new attributes must preserve the `VETH_INFO_MAX` convention. Since this file does not define payload structures, consumers must use the rtnetlink contract for nested peer data.

## Test/Build Signals
Signals include compiling userspace networking tools, netlink policy tests for veth link creation, and runtime tests that create a veth pair with peer attributes and verify both endpoints are configured as expected.
