# Research: sources/linux/drivers/infiniband/ulp/ipoib/ipoib_verbs.c

## Purpose
`ipoib_verbs.c` contains the low-level RDMA verbs setup and multicast attach helpers for IPOIB. It modifies the UD QP through operational states, creates CQs and the UD QP, initializes send/receive WR templates, attaches/detaches multicast groups, cleans up transport resources, and maps IB async events to IPOIB flush levels.

## Important APIs and Data Structures
Exported functions are `ipoib_mcast_attach()`, `ipoib_mcast_detach()`, `ipoib_init_qp()`, `ipoib_transport_dev_init()`, `ipoib_transport_dev_cleanup()`, and `ipoib_event()`. The file uses `struct ib_qp_attr`, `struct ib_qp_init_attr`, and `struct ib_cq_init_attr` to create and configure RDMA objects. It fills `priv->tx_sge`, `priv->tx_wr`, `priv->rx_sge`, and `priv->rx_wr`, and updates `priv->max_send_sge`.

## Control Flow
Transport initialization first initializes connected mode so receive CQ sizing can account for CM capacity. It creates receive and send CQs on alternating completion vectors, requests receive CQ notification, creates the UD QP with flags based on kernel/HCA capabilities, requests send CQ notification, initializes SGE lkeys and WR templates, enables SG when supported, and records max send SGE. `ipoib_init_qp()` transitions the QP RESET/INIT/RTR/RTS with Q_Key, port, P_Key index, and SQ PSN. Multicast attach verifies the P_Key is still present, optionally updates Q_Key on the QP, then calls `ib_attach_mcast()`. Cleanup destroys QP and CQs. `ipoib_event()` filters events by port and schedules light, normal, or heavy flush work.

## Dependencies
The file depends directly on RDMA verbs for QP/CQ/SRQ-related setup, P_Key lookup, multicast attach/detach, and async events. It also depends on connected-mode initialization from `ipoib_cm.c`, CQ callbacks and flush work from `ipoib_ib.c`, and common private state from `ipoib.h`.

## Integration Points
`ipoib_main.c` calls `ipoib_transport_dev_init()` during device initialization and `ipoib_transport_dev_cleanup()` during uninit. `ipoib_ib.c` calls `ipoib_init_qp()` during open. `ipoib_multicast.c` reaches attach/detach through `rdma_netdev` callbacks set in `ipoib_intf_init()`. The IB event handler is registered for parent devices in main initialization and drives flush work throughout the driver.

## Risks
CQ sizing must match all UD and optional CM work requests; underestimation risks lost completions or creation failure. Initialization has multiple cleanup exits and must destroy only resources that were successfully created. `ipoib_transport_dev_cleanup()` destroys CQs after QP destruction and assumes valid CQ pointers once transport init succeeded. Event-to-flush mapping is coarse but affects whether P_Key changes trigger full reopen.

## Test and Build Signals
Build should cover devices with and without CM, TSO, multicast-loopback blocking, managed flow steering, and RDMA netdev OPA capabilities. Runtime signals include successful QP/CQ creation, QP state transitions, multicast attach/detach, event-triggered flush behavior for port active/error, LID change, P_Key change, client reregister, and GID change when the device address is not user-controlled.
