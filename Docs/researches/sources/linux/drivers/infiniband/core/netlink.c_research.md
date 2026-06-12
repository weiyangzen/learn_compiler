# Research: sources/linux/drivers/infiniband/core/netlink.c

## Purpose
`netlink.c` is the common RDMA netlink transport dispatcher. It owns the per-RDMA-net namespace netlink socket, validates RDMA netlink client/op pairs, registers client callback tables, dispatches incoming messages to doit or dump callbacks, enforces admin permissions, and provides unicast/multicast send helpers.

## Important APIs/Data Structures
- `rdma_nl_register()` and `rdma_nl_unregister()` install and remove callback tables by RDMA netlink client index.
- `rdma_nl_chk_listeners()` checks listeners in a multicast group on `init_net`.
- `ibnl_put_msg()` and `ibnl_put_attr()` are exported helpers for constructing netlink messages.
- `rdma_nl_unicast()`, `rdma_nl_unicast_wait()`, and `rdma_nl_multicast()` send skbs through the namespace RDMA netlink socket.
- `rdma_nl_init()`/`rdma_nl_exit()` initialize and validate callback table state; `rdma_nl_net_init()`/`rdma_nl_net_exit()` create and release per-net sockets.
- `rdma_nl_types[]` stores each client's callback table and an rw-semaphore that synchronizes command execution with unregister.

## Control Flow
- Incoming skbs are delivered to `rdma_nl_rcv()`, which calls `rdma_nl_rcv_skb()` with `rdma_nl_rcv_msg()` as the message callback.
- `rdma_nl_rcv_skb()` iterates netlink headers, skips malformed/control messages, allows non-request messages only for `RDMA_NL_LS`, invokes the dispatcher, and sends ACKs when requested or on error.
- `rdma_nl_rcv_msg()` splits the message type into client index and operation, validates it with `is_nl_msg_valid()`, obtains the callback table under the client rwsem, enforces `RDMA_NL_ADMIN_PERM`, and chooses dump or doit execution.
- `get_cb_table()` rejects unsupported non-init net namespaces except for NLDEV, lazily requests the client module once when no callback table is installed, and rejects operations without either a dump or doit handler.
- Dump operations use `netlink_dump_start()` with the selected callback; LS and IWCM have special legacy dispatch behavior.

## Dependencies
- Depends on Linux netlink, net namespace, generic netns, socket, and module APIs.
- Uses RDMA netlink definitions from `<rdma/rdma_netlink.h>` and RDMA namespace state from `core_priv.h`.
- Relies on client modules such as NLDEV, IWCM, and LS to register `struct rdma_nl_cbs` tables.

## Integration Points
- `nldev.c` registers the `RDMA_NL_NLDEV` callback table through this file.
- Other RDMA netlink clients register their own tables and can be autoloaded with `request_module("rdma-netlink-subsys-%u", type)`.
- Per-net RDMA netlink sockets are held in `struct rdma_dev_net` and used by all exported send helpers.
- `MODULE_ALIAS_NET_PF_PROTO(PF_NETLINK, NETLINK_RDMA)` ties module autoloading to the RDMA netlink protocol.

## Risks
- `RDMA_NL_NUM_CLIENTS` is guarded by `BUILD_BUG_ON`; adding a client requires updating `max_num_ops`.
- Callback table lifetime relies on rwsem protection plus release-store/READ_ONCE semantics; unregister must wait for active operations.
- Only NLDEV is allowed outside `init_net`; changing namespace support requires auditing all clients.
- LS intentionally accepts some non-request messages and overloads `NLM_F_ROOT`, so generic dispatch changes can break path-record behavior.
- The socket is created with `NL_CFG_F_NONROOT_RECV`; individual admin-only commands must correctly set and enforce `RDMA_NL_ADMIN_PERM`.

## Test/Build Signals
- Compile-time signal includes the `BUILD_BUG_ON(RDMA_NL_NUM_CLIENTS != 6)` assertion.
- Runtime tests should cover NLDEV command dispatch, dump dispatch, admin permission rejection, callback unregister while commands are active, net namespace behavior, multicast notifications, and module autoload when a client table is absent.
- Failure logs on exit warn if any client callback table remains registered.
