# Research: sources/linux/drivers/infiniband/core/user_mad.c

## Purpose

This file implements userspace Management Datagram access for InfiniBand-capable RDMA ports. It creates `umadN` character devices for MAD send/receive, optional `issmN` devices for subnet-manager ownership, registers per-file MAD agents, queues received and send-completion packets to userspace, and exposes ABI/device metadata through sysfs and RDMA netlink.

## Important APIs/Data Structures

- `struct ib_umad_port` represents a port device pair: normal UMAD cdev/device, optional SMI cdev/device, subnet-manager semaphore, file list, RDMA device pointer, and port number.
- `struct ib_umad_device` is a refcounted flexible container for all UMAD ports on one RDMA device.
- `struct ib_umad_file` is per-open state with registered MAD agents, receive/send queues, synchronization, P_Key ABI mode, and a dead-agent flag for hot-unplug.
- `struct ib_umad_packet` represents either a received MAD or a send timeout/completion notification returned through `read()`.
- `ib_umad_reg_agent()` and `ib_umad_reg_agent2()` register userspace MAD agents for QP0/QP1 and management class filters.
- `ib_umad_read()` and `ib_umad_write()` implement packet receive and send.
- `ib_umad_add_one()` and `ib_umad_remove_one()` are RDMA client callbacks that create and remove per-port character devices.

## Control Flow

- Module initialization reserves fixed and dynamic character-device ranges, registers the `infiniband_mad` class, and registers `umad` plus `issm` RDMA clients.
- When an RDMA device is added, `ib_umad_add_one()` allocates an `ib_umad_device`, iterates valid ports, and calls `ib_umad_init_port()` for ports that support MADs. Each port gets `umadN`, and SMI-capable ports also get `issmN`.
- Opening `umadN` checks that the port is still live and accessible from the caller network namespace, allocates `ib_umad_file`, initializes queues and locks, and links it into the port file list.
- Ioctls register and unregister MAD agents. Registration validates QPN, management class, OUI, method masks, flags, and available slots, then calls `ib_register_mad_agent()` with send and receive callbacks.
- `ib_umad_write()` copies the userspace MAD header and first RMPP header, validates the agent, builds an AH from LID/GRH fields, creates an `ib_mad_send_buf`, copies simple or RMPP payload data, rewrites request TIDs with the agent high TID, rejects duplicate outstanding transactions, posts the send, and tracks it on `send_list`.
- `recv_handler()` converts an incoming MAD WC into an `ib_umad_packet`, fills userspace header metadata including LID, SL, path bits, P_Key index, and optional GRH fields, and queues it on the receive list.
- `send_handler()` removes completed sends, destroys AH/send buffers, and queues a timeout packet back to userspace when the send status is `IB_WC_RESP_TIMEOUT_ERR`.
- `ib_umad_read()` blocks until a queued packet is available, copies either received MAD data or send-status data to userspace, supports RMPP multi-segment copying, and requeues the packet if userspace supplied an insufficient buffer.
- Hot removal calls `ib_umad_kill_port()`, deletes cdevs, marks the port dead, wakes readers, unregisters all agents, frees the IDA slot, and drops device references.

## Dependencies

- RDMA MAD APIs: `ib_register_mad_agent`, `ib_unregister_mad_agent`, `ib_post_send_mad`, `ib_create_send_mad`, `ib_free_send_mad`, `ib_free_recv_mad`, RMPP helpers, MAD class helpers, and AH creation/destruction.
- RDMA port capability helpers select MAD, SMI, OPA MAD, and namespace access behavior.
- Kernel character-device infrastructure: `cdev_device_add`, `cdev_device_del`, device classes, fixed and dynamic major/minor ranges, sysfs attributes, poll, compat ioctl, semaphores, mutexes, spinlocks, and wait queues.
- Tracepoints are enabled through `trace/events/ib_umad.h`.

## Integration Points

- Userspace opens `/dev/infiniband/umadN`, registers agents with `IB_USER_MAD_REGISTER_AGENT` or `IB_USER_MAD_REGISTER_AGENT2`, writes MADs, reads received MADs or timeout notifications, and polls for readiness.
- `issmN` gives exclusive subnet-manager access by setting `IB_PORT_SM` on open and clearing it on close, serialized by `sm_sem`.
- RDMA netlink can map an RDMA device/port to UMAD or ISSM character devices through `get_nl_info` callbacks.
- Sysfs exposes per-device `ibdev`, `port`, and class-level `abi_version` attributes.

## Risks

- Per-file agent lifetime races with callbacks, close, and hot-unplug. The `agents_dead` flag, file mutex, port file mutex, and send lock must stay consistent.
- Receive queue growth is capped by `MAX_UMAD_RECV_LIST_SIZE`; if readers stop consuming, new received MADs can be dropped.
- RMPP copying crosses multiple receive buffers and has special `-ENOSPC` behavior that returns only the first segment when userspace's buffer is too small.
- Duplicate detection is intentionally stricter than the MAD spec for same TID and management class. This may reject unusual but technically possible userspace traffic patterns.
- P_Key index support changes header size. The compatibility path warns old users that did not enable the newer ABI before registering an agent.

## Test/Build Signals

- Build signal: module initialization must register the fixed major region, dynamic range, class, RDMA clients, and tracepoints without unresolved MAD symbols.
- Runtime signal: `umadN` devices appear for MAD-capable ports, `issmN` appears for SMI-capable ports, and sysfs attributes show the RDMA device name, port, and ABI version.
- ABI signal: registering/unregistering agents, sending MADs on QP0/QP1, receiving MADs, timeout notifications, RMPP messages, poll wakeups, and compat registration all exercise separate paths.
- Hotplug signal: removing an RDMA device should wake blocking readers with error behavior, unregister agents, delete cdevs, and permit open file cleanup without use-after-free.
