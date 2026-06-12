# Research: sources/linux/include/uapi/linux/tipc.h

## Purpose
`tipc.h` defines the Transparent Inter-Process Communication socket ABI. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `tipc_socket_addr, tipc_service_addr, tipc_service_range, tipc_scope, tipc_subscr, tipc_event, sockaddr_tipc, tipc_group_req, tipc_sioc_ln_req, tipc_sioc_nodeid_req, and 1 more`; ioctl or command macros `SIOCGETLINKNAME, SIOCGETNODEID`; and notable constants/attributes `TIPC_NODE_STATE, TIPC_TOP_SRV, TIPC_LINK_STATE, TIPC_RESERVED_TYPES, TIPC_MAX_USER_MSG_SIZE, TIPC_LOW_IMPORTANCE, TIPC_MEDIUM_IMPORTANCE, TIPC_HIGH_IMPORTANCE, TIPC_CRITICAL_IMPORTANCE, TIPC_OK, TIPC_ERR_NO_NAME, TIPC_ERR_NO_PORT, TIPC_ERR_NO_NODE, TIPC_ERR_OVERLOAD, and 57 more`.
The header exposes 80 preprocessor definitions, 11 named struct/union/enum references, and 2 enum entries or anonymous-enum constants detected from the file.

## Control flow
applications create AF_TIPC sockets, bind/connect to name or name-sequence addresses, subscribe to topology events, set importance/group options, and use SIOCGETLINKNAME/SIOCGETNODEID ioctls. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/types.h>, <linux/sockios.h>. These are the only dependencies visible in the listed source file.

## Integration points
depends on linux/types.h and linux/sockios.h and is shared by TIPC sockets, topology server clients, and management tools. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
address unions and subscription filters are protocol ABI; scope, timeout, and cancel/filter flags must be interpreted carefully across cluster versions. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/tipc.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
