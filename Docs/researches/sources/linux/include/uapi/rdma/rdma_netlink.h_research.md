# Research: sources/linux/include/uapi/rdma/rdma_netlink.h

## Purpose
Defines RDMA netlink families, groups, message type helpers, IWPM port-mapper commands/attributes, local service path-resolution messages, and the large NLDEV device/resource/statistics management interface.

## Important APIs/Data Structures
- `RDMA_NL_GET_CLIENT`, `RDMA_NL_GET_OP`, and `RDMA_NL_GET_TYPE` encode/decode RDMA netlink message types.
- `IWPM_UABI_VERSION_MIN`, `IWPM_UABI_VERSION`, IWPM op enums, and `IWPM_NLA_*` enums define iWARP port mapper traffic.
- `struct rdma_ls_resolve_header`, `rdma_ls_ip_resolve_header`, `rdma_nla_ls_gid`, and `LS_NLA_*` enums define local service path/IP resolution.
- `enum rdma_nldev_command`, `rdma_nldev_attr`, counter mode/mask enums, device type/name assignment enums, and notify event enums define device, port, resource, stat, chardev, monitor, and FRMR-pool netlink APIs.

## Control Flow
- Clients construct netlink messages with a family/client and operation code, then attach attributes from the matching enum.
- IWPM flows register a process, manage/query/remove port mappings, exchange map info, and negotiate ABI version via hello.
- NLDEV flows dump or get devices/ports/resources/stats, set system/device options, create/delete software devices, and monitor register/netdev/name events.

## Dependencies
- Includes `<linux/types.h>`; local-service comments refer to path-record data defined in `ib_user_sa.h`.

## Integration Points
- Used by RDMA netlink clients such as `rdma` tooling, system management daemons, iWARP port mapper users, and kernel RDMA core.
- Complements uverbs ioctls by exposing discovery, resource inspection, statistics, and administrative controls over netlink.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- The NLDEV attribute enum explicitly warns that order is ABI; inserting values in the middle changes existing message meanings.
- Attribute byte-order and nesting rules must match the comments; netlink parsers can silently misreport data otherwise.
- Mandatory attribute flags and type masks rely on netlink flag bits and must be preserved.

## Test/Build Signals
- Build signal is successful compilation of RDMA netlink users and kernel handlers.
- Runtime signals are `rdma` netlink dumps returning expected device/port/resource/stat attributes, IWPM version negotiation, and monitor events firing for registration or netdev changes.

