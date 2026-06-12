# Research: sources/linux/include/uapi/linux/psp.h

## Purpose
Defines the generic-netlink ABI for PSP-capable network device state, associations, keys, statistics, and commands.

## Important APIs/Data Structures
Exports `enum psp_version`, nested attribute families for device, association, keys, and stats (`PSP_A_*`), and command identifiers such as `PSP_CMD_DEV_GET`, device notifications, key rotation, RX/TX association, and stats retrieval.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: none found in this header. Representative enums: `psp_version`. Representative macros: `_UAPI_LINUX_PSP_H`, `PSP_FAMILY_NAME`, `PSP_FAMILY_VERSION`, `PSP_MCGRP_MGMT`, `PSP_MCGRP_USE`.

## Control Flow
Userspace speaks generic netlink to discover or configure PSP devices, manage security associations and keys, rotate keys, and read statistics; kernel sends notifications for device and key changes.

## Dependencies
Self-contained netlink constants using standard UAPI enum conventions. Include guard: `_UAPI_LINUX_PSP_H`.

## Integration Points
Used by PSP networking control planes, kernel netlink family handlers, device drivers exposing PSP offload/state, and monitoring tools.

## Risks
Attribute numbering and notification command semantics are stable ABI. Key and association attributes are security-sensitive and require strict policy validation in users.

## Test/Build Signals
Signals include generic-netlink family dump tests, userspace compile checks, netlink policy tests for each `PSP_A_*` family, and key rotation/stat notification integration tests.
