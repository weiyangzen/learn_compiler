# Research: sources/linux/include/uapi/linux/fou.h

## Purpose
This generated header defines the Foo-over-UDP generic-netlink ABI for configuring UDP encapsulation endpoints.

## Important APIs/Data Structures
It exports `FOU_GENL_NAME`, `FOU_GENL_VERSION`, encapsulation types `FOU_ENCAP_DIRECT` and `FOU_ENCAP_GUE`, attributes such as port, address family, IP protocol, encapsulation type, checksum behavior, local/peer IPv4 and IPv6 addresses, peer port, and ifindex, plus commands `FOU_CMD_ADD`, `FOU_CMD_DEL`, and `FOU_CMD_GET`.

## Control Flow
Userspace sends generic-netlink messages to the `"fou"` family with add, delete, or get commands. The kernel validates attributes and creates, removes, or reports UDP tunnel sockets/configuration.

## Dependencies
The header is standalone generated UAPI. Its source of truth is noted as `Documentation/netlink/specs/fou.yaml`.

## Integration Points
It integrates with generic netlink, IP tunnel implementations, GUE/FOU encapsulation paths, and YNL-generated tooling.

## Risks
The file is generated and should not be manually edited. Attribute and command values are wire ABI and must remain append-compatible.

## Test/Build Signals
Signals include YNL regeneration, netlink policy compilation, tunnel configuration selftests, and iproute2 or YNL client tests for add/delete/get.
