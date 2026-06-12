# Research: sources/linux/include/uapi/rdma/ib_user_sa.h

## Purpose
Defines userspace Subnet Administrator path and service record structures used by RDMA CM and local service path resolution.

## Important APIs/Data Structures
- `struct ib_path_rec_data` carries raw path-record payload bytes.
- `struct ib_user_path_rec` exposes path-record fields such as GIDs, LID, service ID, flow label, hop/traffic class, reversible flag, pkey, SL, MTU, rate, packet lifetime, and preference selectors.
- `struct ib_user_service_rec` represents service records with ID, GID, P_Key, lease, key, name, and data fields.

## Control Flow
- The header has no functions; RDMA CM and netlink path-resolution flows fill or consume these records as payload data.
- Resolution logic treats selector fields and component masks outside this header while the structures preserve the user-visible record layout.

## Dependencies
- Includes `<linux/types.h>`.

## Integration Points
- Included by `rdma_user_cm.h` for route/path query responses and by `rdma_netlink.h` local service attributes conceptually.
- Used by user-space RDMA connection managers and SA query tools.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Several fields are network/fabric identifiers with implicit byte-order expectations; consumers must follow RDMA/IB conventions.
- Path record layout changes would break CM route queries and local service resolution.

## Test/Build Signals
- Build signal is successful inclusion by RDMA CM utilities.
- Runtime signals are route query responses with valid GIDs/LIDs/SL/MTU/rate fields and service record data matching SA expectations.

