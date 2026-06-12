# Research: sources/linux/drivers/block/drbd/drbd_nl.c

## Purpose

This file is the DRBD generic-netlink control plane. It validates and executes administrative commands, marshals request/response payloads, manages resource/device/connection lifecycle operations, and broadcasts asynchronous DRBD state notifications to listeners. It is the main boundary between user-space control tools and in-kernel DRBD reconfiguration/state reporting.

## Important APIs/Data Structures

- Generic-netlink command entry points:
  - object creation/destruction: `drbd_adm_new_resource`, `drbd_adm_del_resource`, `drbd_adm_new_minor`, `drbd_adm_del_minor`, `drbd_adm_down`
  - role/disk/network operations: `drbd_adm_set_role`, `drbd_adm_attach`, `drbd_adm_detach`, `drbd_adm_connect`, `drbd_adm_disconnect`, `drbd_adm_disk_opts`, `drbd_adm_net_opts`, `drbd_adm_resource_opts`, `drbd_adm_resize`
  - maintenance/state operations: `drbd_adm_invalidate`, `drbd_adm_invalidate_peer`, `drbd_adm_pause_sync`, `drbd_adm_resume_sync`, `drbd_adm_suspend_io`, `drbd_adm_resume_io`, `drbd_adm_outdate`, `drbd_adm_start_ov`, `drbd_adm_new_c_uuid`
  - query/dump operations: `drbd_adm_get_status`, `drbd_adm_get_status_all`, `drbd_adm_dump_resources`, `drbd_adm_dump_devices`, `drbd_adm_dump_connections`, `drbd_adm_dump_peer_devices`, `drbd_adm_get_initial_state`, `drbd_adm_get_timeout_type`
- Request scaffolding:
  - `drbd_adm_prepare()`
  - `drbd_pre_doit()`
  - `drbd_post_doit()`
  - `drbd_genl_cmd_flags[]`
  - `struct drbd_config_context`
- Reply helpers:
  - `drbd_adm_send_reply`
  - `drbd_msg_put_info`
  - `drbd_msg_sprintf_info`
- Notification and event pipeline:
  - `drbd_bcast_event`
  - `notify_resource_state`
  - `notify_device_state`
  - `notify_connection_state`
  - `notify_peer_device_state`
  - `notify_helper`
  - `get_initial_state`
- Helper execution:
  - `setup_khelper_env`
  - `drbd_khelper`
  - `conn_khelper`
- Configuration/state support routines:
  - `drbd_md_set_sector_offsets`
  - `drbd_suspend_io` / `drbd_resume_io`
  - `conn_try_outdate_peer`
  - `conn_reconfig_start` / `conn_reconfig_done`
  - `device_to_info`, `device_to_statistics`, `connection_to_info`, `peer_device_to_info`, `peer_device_to_statistics`, `resource_to_info`

Important state holders visible in this file include `struct drbd_device`, `struct drbd_resource`, `struct drbd_connection`, `struct drbd_peer_device`, `struct net_conf`, `struct disk_conf`, `struct drbd_backing_dev`, plus sequence counters `drbd_genl_seq` and `notify_genl_seq`.

## Control Flow

The generic-netlink request lifecycle is centralized:

- `drbd_pre_doit()` allocates a `drbd_config_context`, derives per-command requirements from `drbd_genl_cmd_flags[]`, and calls `drbd_adm_prepare()`.
- `drbd_adm_prepare()` checks privileges, allocates a reply skb, copies validated config context attributes into the reply, resolves the referenced minor/resource/connection, and takes references to objects that must survive command execution.
- Individual `drbd_adm_*` handlers inspect `adm_ctx->reply_dh->ret_code` first, then parse command-specific attributes, take `adm_mutex` or other locks, perform the requested state/configuration change, and place the final return code into the reply header.
- `drbd_post_doit()` sends the reply skb and releases object references.

Several higher-level command families appear repeatedly:

- Lifecycle operations:
  - `drbd_adm_new_resource()` validates the resource name, creates the first connection/resource container, and emits creation notifications.
  - `drbd_adm_new_minor()` creates a volume/minor inside a resource and emits device plus peer-device notifications.
  - `drbd_adm_attach()` allocates and validates a new backing-device configuration, opens block devices, resets leftover resync/error state, and installs disk metadata state under serialized reconfiguration.
  - `drbd_adm_connect()` validates endpoint uniqueness across all resources, allocates/validates `net_conf`, installs crypto transforms, and transitions a resource from standalone toward networked operation.
  - `drbd_adm_down()` is the inverse teardown path: demote, disconnect, detach, delete volumes, then delete the resource.
- Query/dump operations:
  - `drbd_adm_get_status()` serializes one device's current state into the reply skb.
  - `drbd_adm_get_status_all()` and the `drbd_adm_dump_*()` handlers are netlink dump iterators. They preserve progress in `cb->args[]`, revalidate iterator positions each callback, and emit one logical object per dump fragment.
- Notification flow:
  - synchronous operations often emit state-change notifications;
  - `drbd_bcast_event()` multicasts `DRBD_EVENT` messages;
  - the `notify_*_state()` helpers build typed event messages for resources, devices, connections, and peer devices;
  - `drbd_adm_get_initial_state()` walks cached `drbd_state_change` snapshots and replays an "existing state" stream flagged with `NOTIFY_EXISTS`.
- Helper execution:
  - `drbd_khelper()` and `conn_khelper()` prepare environment variables, sync metadata, invoke `call_usermodehelper`, and broadcast helper-call/helper-result notifications around the invocation.

## Dependencies

- Kernel generic-netlink stack: `struct sk_buff`, `struct genl_info`, `struct netlink_callback`, `genlmsg_put*`, `genlmsg_reply`, multicast helpers, nested attributes, dump callbacks.
- DRBD internal control/state APIs from included local headers:
  - core object lookup/creation/destruction
  - state engine transitions
  - request-state helpers
  - metadata sync and bitmap IO
  - connection/device statistics and status serializers
- Kernel block/device, crypto, workqueue, kthread, RCU, IDR, and locking facilities.
- The on-wire protocol contract in `drbd_protocol.h`, especially where negotiated network options trigger messages like `P_PROTOCOL_UPDATE`.

## Integration Points

- User-space DRBD admin tooling integrates here through generic-netlink commands and dump operations.
- Resource/device lifecycle code integrates with DRBD core constructors/destructors, sender threads, metadata management, and state machines.
- Network negotiation integrates with crypto allocation, endpoint address management, protocol-version checks, and subsequent send-path updates such as sync parameter or protocol update packets.
- Observability integrates in two directions:
  - synchronous replies for immediate admin command results;
  - asynchronous multicast notifications and helper events for watchers.
- The file also bridges external helper scripts into DRBD workflows by exporting peer address information via environment variables and invoking `drbd_usermode_helper`.

## Risks

- Concurrency is a first-order concern. The file mixes `genl_lock`, `adm_mutex`, `conf_update`, `data.mutex`, `notification_mutex`, RCU, IDR iteration, and object krefs. Lock-order mistakes or missing reference holds would be high-impact.
- Dump callbacks are explicitly not protected by `genl_lock()`, so the iterator code relies on revalidation and tolerates objects being created or deleted mid-dump. That reduces crashes but can still produce incomplete or moving-target snapshots.
- Many operations are multi-stage and partially reversible only by teardown paths. For example, attach/connect reconfiguration allocates resources, opens devices, and updates live pointers under several locks.
- Notification emission can fail with allocation or message-size errors. The file logs those failures, but external listeners may miss state changes.
- Helper execution runs user-mode programs from kernel context. Misconfiguration of `drbd_usermode_helper`, long helper runtimes, or unexpected exit codes directly affect administrative behavior and event flow.
- The code is strongly coupled to protocol-version and feature-negotiation rules. Mis-gating a behavior change around `agreed_pro_version` or negotiated feature flags could break compatibility or online reconfiguration.

## Test/Build Signals

- Build signal: the command matrix is explicit in `drbd_genl_cmd_flags[]`, which makes missing preconditions visible at compile/read time.
- Runtime validation signal: many handlers convert attribute-parsing errors into DRBD-specific return codes and human-readable `T_info_text` reply strings.
- Configuration signal: privilege checks (`CAP_NET_ADMIN`, conditional exclusion of sensitive fields for non-`CAP_SYS_ADMIN`) show different user-visible behavior depending on credentials.
- Compatibility signal: `drbd_adm_net_opts()` only sends `P_PROTOCOL_UPDATE` when the connection is established enough and protocol version is at least 100, revealing version-gated runtime behavior.
- There are no direct unit tests in the file. The main observable validation paths are successful netlink requests, consistent dump iteration, emitted multicast notifications, and correct helper invocation behavior at runtime.
