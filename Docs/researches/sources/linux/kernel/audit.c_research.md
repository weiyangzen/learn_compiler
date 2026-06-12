# Research: sources/linux/kernel/audit.c

## Purpose

`audit.c` is the core audit subsystem gateway between kernel producers and userspace audit consumers. It initializes audit state, owns the netlink control/data path, tracks auditd connection state, queues records to `kauditd`, implements audit configuration commands, formats audit records, logs task/LSM/network metadata, and manages loginuid/session state.

## Important APIs and Data Structures

- Global state includes `audit_initialized`, `audit_enabled`, `audit_default`, `audit_failure`, rate/backlog limits, lost counters, `audit_inode_hash`, and audit feature flags.
- `struct audit_net` stores the per-network-namespace audit netlink socket.
- `struct auditd_connection` tracks auditd pid, portid, and net namespace under RCU plus `auditd_conn_lock`.
- `struct audit_buffer` holds one or more formatted netlink skbs plus stamp/context/gfp metadata.
- `audit_log_start()`, `audit_log_format()`, `audit_log_end()`, and `audit_log()` are the primary record formatting APIs.
- `audit_receive()` and `audit_receive_msg()` process netlink control messages.
- `kauditd_thread()` drains main, retry, and hold queues.
- `audit_set_loginuid()`, `audit_signal_info()`, `audit_log_task_info()`, `audit_log_nf_skb()`, and LSM context logging helpers provide common audit producers.

## Control Flow

Boot initialization allocates the audit buffer cache, initializes queues and inode hash buckets, registers per-net netlink operations, marks audit initialized, starts `kauditd`, and emits an initialized record. Boot parameters `audit=` and `audit_backlog_limit=` adjust initial state before or during init.

Userspace control messages arrive on the audit netlink socket and are serialized with `audit_cmd_mutex`. `audit_receive_msg()` checks namespace/capability permissions, handles status get/set, auditd registration/unregistration, features, user messages, rule add/delete/list operations, tree trimming/equivalence, signal info, and tty audit settings. Replies are sent through short-lived kthreads to avoid deadlocks while the control mutex is held.

Record generation starts with `audit_log_start()`, which filters exclude rules, applies backlog waiting/loss policy unless the caller is auditd or owns the control mutex, allocates an `audit_buffer`, assigns a timestamp/serial, and writes the common prefix. Formatting appends text or auxiliary records. `audit_log_end()` queues skbs on `audit_queue` and wakes `kauditd`.

`kauditd_thread()` tries to flush hold and retry queues to the registered auditd connection, multicasts main-queue records to listeners, unicasts to auditd when connected, and moves failed records to retry/hold/drop paths with loss accounting.

## Dependencies

The file depends on netlink, network namespaces, skbs, kthreads, wait queues, RCU, spinlocks, mutexes, LSM secctx APIs, credentials/capabilities, tty state, freezer support, pid namespaces, audit filter/rule APIs, and syscall audit context helpers.

## Integration Points

Audit producers throughout the kernel call exported logging APIs. `auditfilter.c` supplies filtering and rule mutation. `audit_tree.c`, `audit_watch.c`, and `audit_fsnotify.c` support path/tree/exe rules used by control messages. Userspace auditd and auditctl interact through `NETLINK_AUDIT`. LSMs register subject/object context providers through `audit_cfg_lsm()`.

## Risks

Backlog and rate-limit policy can drop records, intentionally logging loss according to `audit_failure`. Auditd connection replacement is carefully controlled; mistakes can lose queued records or allow unauthorized replacement. Netlink namespace support is restricted to init user/pid namespaces for control operations. Formatting helpers must handle allocation failures without corrupting skb state. Multiple LSM contexts create auxiliary records, so consumers must handle split records sharing a stamp/serial.

## Test and Build Signals

Build signal is `CONFIG_AUDIT` for `audit.o`. Runtime signals include netlink socket creation, `kauditd` startup, audit status get/set replies, auditd registration and queue flushing, correct record prefixes with serials, lost-record counters under overload, multicast listener logging, loginuid permission enforcement, and successful audit filter/rule command integration.
