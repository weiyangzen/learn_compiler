# Research: sources/linux/drivers/infiniband/ulp/ipoib/ipoib_multicast.c

## Purpose
`ipoib_multicast.c` manages IPoIB multicast groups, including the mandatory broadcast group, user-requested multicast memberships, send-only multicast emulation, multicast packet queuing, SA join/leave operations, carrier enablement after broadcast join, and debug iterators for multicast state.

## Important APIs and Data Structures
The file exports `ipoib_mcast_join_task()`, `ipoib_mcast_carrier_on_task()`, `ipoib_mcast_start_thread()`, `ipoib_mcast_stop_thread()`, `ipoib_mcast_send()`, `ipoib_mcast_dev_flush()`, `ipoib_mcast_restart_task()`, `ipoib_mcast_remove_list()`, and `ipoib_check_and_add_mcast_sendonly()`. Debug builds export `ipoib_mcast_iter_*()`. `struct ipoib_mcast` instances are stored in `priv->multicast_tree`, `priv->multicast_list`, and `priv->broadcast`, with flags for found, send-only, busy, and attached state.

## Control Flow
The multicast thread is scheduled when the device becomes operational. It first ensures the IB port is active and the device address is set, creates the broadcast group if needed, joins/attaches it, updates multicast MTU/Q_Key, and queues carrier-on work. After broadcast attach, it iterates user multicast entries and starts SA joins, respecting backoff delays. Join completion calls `ipoib_mcast_join_finish()` to attach the QP, build an AH, and replay queued packets.

`ipoib_mcast_send()` drops if the device is not operational or broadcast is unavailable. For unknown multicast destinations it creates a send-only group, queues the skb with the pseudo header restored, and schedules the join task. For known groups with AHs it creates or reuses a neighbor entry and sends to `IB_MULTICAST_QPN`. Restart work reconciles the netdevice multicast address list with the internal tree, adds new joins, removes stale non-send-only groups, and can ignore userspace-managed groups when umcast is enabled. Flush removes all multicast entries and waits for in-flight joins before detach/free.

## Dependencies
The file depends on Linux multicast address lists, skb queues, rtnl locking, completions, and workqueues. RDMA dependencies include `ib_sa_join_multicast()`, `ib_sa_free_multicast()`, `ib_sa_get_mcmember_rec()`, AH attribute construction, and lower `rdma_netdev` attach/detach/send callbacks.

## Integration Points
`ipoib_ib_dev_up()` starts the multicast thread and `ipoib_ib_dev_down()` stops and flushes it. `ipoib_start_xmit()` calls `ipoib_mcast_send()` for multicast packets. `ipoib_verbs.c` supplies `ipoib_mcast_attach()` and `ipoib_mcast_detach()` as lower callbacks. `ipoib_main.c` uses restart work from RX-mode changes and deletes neighbors by multicast GID when groups are freed. `ipoib_fs.c` displays iterator snapshots.

## Risks
Broadcast join gates carrier and all multicast operation; failures cause delayed retries and a stalled multicast plane. Join completion must set `mcast->mc` before clearing busy to avoid races. Send-only groups retry only once in some failure cases before dropping queued packets. Restart and flush paths manipulate the multicast tree/list under locks but perform leave/free outside, so list state and completion waits are critical.

## Test and Build Signals
Runtime tests should include interface up with successful broadcast join, carrier transition only after active port and broadcast attach, IPv4/IPv6 multicast address add/remove, send-only multicast sends, umcast behavior for userspace-managed groups, flush on down, retry/backoff on SA failures, and debugfs multicast output under `CONFIG_INFINIBAND_IPOIB_DEBUG`.
