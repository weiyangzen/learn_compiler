# Research: sources/linux/include/uapi/linux/lockd_netlink.h

## Purpose
This header defines the generic netlink family metadata and attribute/operation IDs for the NFS lockd userspace interface.

## Important APIs/data structures
- `LOCKD_FAMILY_NAME` and `LOCKD_FAMILY_VERSION` identify the netlink family.
- Server attributes include `LOCKD_A_SERVER_GRACETIME`, `LOCKD_A_SERVER_TCP_PORT`, and `LOCKD_A_SERVER_UDP_PORT`, with `LOCKD_A_SERVER_MAX` for policy sizing.
- Operations include `LOCKD_CMD_SERVER_SET` and `LOCKD_CMD_SERVER_GET`, with `LOCKD_CMD_MAX` for command bounds.
- The file is generated from `Documentation/netlink/specs/lockd.yaml` by the YNL generator.

## Control flow
Userspace discovers the `lockd` generic netlink family, sends a server get or set command, and exchanges the server grace-time and TCP/UDP port attributes according to the kernel policy generated from the YAML spec.

## Dependencies
The file is standalone apart from generic netlink conventions in consumers.

## Integration points
It integrates with lockd/NFS tooling, generic netlink family registration/policy code, and YNL-generated userspace/kernel descriptions.

## Risks
Because this is generated UAPI, manual edits would be overwritten and should go through the YAML source. Attribute and command numbering are ABI; renumbering would break existing netlink clients. Max constants must continue to track the last public ID for policy validation.

## Test/build signals
Signals include generic netlink family discovery tests, command policy validation, and UAPI compile checks that ensure max constants match the last public IDs.
