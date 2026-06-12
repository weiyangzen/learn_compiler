# Research: sources/linux/include/uapi/rdma/rdma_user_cm.h

## Purpose
Defines the RDMA userspace connection manager command and event ABI. It lets user space create IDs, bind/resolve/listen/connect/accept/reject/disconnect, query addresses/routes/paths/services, join multicast, migrate IDs, set options, initialize QP attributes, and receive CM events.

## Important APIs/Data Structures
- `RDMA_USER_CM_ABI_VERSION` and `RDMA_MAX_PRIVATE_DATA` define ABI version and event private-data limits.
- Command IDs enumerate create/destroy/bind/resolve/query/connect/listen/accept/reject/disconnect/init_qp_attr/notify/join_mcast/get_event/set_option/migrate/IB service operations.
- `struct rdma_ucm_cmd_hdr` prefixes commands; many `rdma_ucm_*` structs define command requests and responses.
- `struct rdma_ucm_conn_param`, `rdma_ucm_ud_param`, `rdma_ucm_ece`, and `rdma_ucm_event_resp` describe connection parameters and async events.

## Control Flow
- A client creates an ID, binds or resolves addresses, resolves route, optionally queries path data, then connects or listens and accepts/rejects incoming requests.
- Events are retrieved with `rdma_ucm_get_event`; user space acknowledges by issuing follow-up commands such as accept, reject, disconnect, or migrate.
- Multicast and IB service flows use separate command structures but share the same command header/event channel style.

## Dependencies
- Includes `<linux/types.h>`, `<linux/socket.h>`, `<linux/in6.h>`, `<rdma/ib_user_verbs.h>`, and `<rdma/ib_user_sa.h>`.

## Integration Points
- Used by librdmacm and applications using `/dev/infiniband/rdma_cm`.
- Integrates socket addressing with verbs resources and SA path records from `ib_user_sa.h`.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Private data length is capped; overlong connection data must be rejected or truncated before entering the ABI.
- Command and event structures mix socket storage, RDMA IDs, QP handles, and path records, so padding and length validation are critical.

## Test/Build Signals
- Build signal is librdmacm or CM tests compiling with ABI version 4.
- Runtime signals are successful client/server connect, route query, event retrieval, multicast join/leave, and disconnect flows.

