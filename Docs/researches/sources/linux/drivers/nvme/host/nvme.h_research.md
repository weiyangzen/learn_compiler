# Research: sources/linux/drivers/nvme/host/nvme.h

## Purpose

`nvme.h` is the central internal header for the NVMe host stack. It defines controller, namespace, subsystem, request, multipath, hwmon, auth, passthrough, zoning, and transport operation contracts shared by NVMe host transport implementations and common host code.

## Important APIs/Data Structures

- Global timing/workqueue declarations: `nvme_io_timeout`, `admin_timeout`, `NVME_IO_TIMEOUT`, `NVME_ADMIN_TIMEOUT`, `nvme_wq`, `nvme_reset_wq`, `nvme_delete_wq`, and `nvme_subsystems_lock`.
- `enum nvme_quirks` and `nvme_quirk_name()` define device workaround bits for APST, identify behavior, command id generation, temperature threshold behavior, DMA limits, and other hardware quirks.
- `struct nvme_request` is the common blk-mq request-private prefix used by transports; helpers include `nvme_req()`, `nvme_req_qid()`, command-id generation, request lookup, completion, and request flags such as `NVME_REQ_USERCMD`.
- `enum nvme_ctrl_state`, `enum nvme_ctrl_flags`, and `struct nvme_ctrl` define the shared controller state machine, queues, device/cdev handles, subsystem membership, capabilities, Identify data, work items, keep-alive, fabrics fields, fault injection, optional multipath/auth/hwmon fields, and controller operations.
- `struct nvme_ctrl_ops` is the transport callback table for register access, free/delete, async events, subsystem reset, printing, P2P DMA, and virtual boundary reporting.
- `struct nvme_subsystem`, `struct nvme_ns_head`, `struct nvme_ns_ids`, and `struct nvme_ns` model NVMe subsystems, shared namespace heads, namespace identifiers, and per-controller namespace paths.
- Multipath declarations expose path lookup, ANA initialization/update/stop, disk/head lifecycle, failover, sysfs attributes, I/O accounting, and no-op stubs when multipath is disabled.
- Passthrough/ioctl declarations expose block, namespace char, namespace-head, controller char, and io_uring command handlers.
- Optional subsystem declarations cover fault injection, zoning, hwmon, host authentication, persistent reservations, and metadata/SGL capability helpers.

## Control Flow

- Transports allocate a transport-specific controller embedding `struct nvme_ctrl`, fill `ctrl->ops`, call `nvme_init_ctrl()`, add the controller, allocate admin/I/O tag sets, drive controller state transitions with `nvme_change_ctrl_state()`, and eventually call delete/uninit/free paths.
- Requests are initialized by transport blk-mq callbacks with `nvme_init_request()` and the request-private `struct nvme_request` prefix. Completion stores status/result with `nvme_try_complete_req()` and then delegates to blk-mq or transport completion.
- Controller readiness checks flow through `nvme_check_ready()`: live controllers accept I/O; fabrics controllers in deleting state can accept queue-live requests; other states delegate to `__nvme_check_ready()`.
- Namespace heads and namespaces are built around `nvme_ns_head` and `nvme_ns`; helpers convert sectors to LBAs, test metadata/protection information, and manage namespace/head references.
- Multipath-enabled builds extend controller identify/update/remove paths with ANA log state, path selection, head disk allocation, and failover. Non-multipath builds compile the same callers against inline stubs.
- Optional hwmon and auth features follow the same pattern: real declarations under config options and inline no-op or unsupported stubs otherwise.

## Dependencies

- Kernel headers for NVMe UAPI, cdevs, PCI, krefs, blk-mq, sed-opal, fault injection, RCU/SRCU, wait queues, T10 PI, ratelimits, and block trace events.
- NVMe UAPI command, log, identify, status, SGL, ANA, and feature constants from `<linux/nvme.h>`.
- Other NVMe host C files provide the function bodies declared here, including core controller management, ioctl passthrough, multipath, hwmon, auth, zoning, sysfs, and transport-specific implementations.
- Conditional compilation controls large parts of the interface: `CONFIG_NVME_MULTIPATH`, `CONFIG_NVME_HWMON`, `CONFIG_NVME_HOST_AUTH`, `CONFIG_FAULT_INJECTION_DEBUG_FS`, and `CONFIG_BLK_DEV_ZONED`.

## Integration Points

- Transport files such as `fc.c` include this header to share request layout, controller state, blk-mq hooks, fabrics flags, and lifecycle APIs.
- `hwmon.c`, `ioctl.c`, and `multipath.c` implement functions declared here and rely on the shared structs for controller, namespace, and request state.
- Block-device and character-device registration uses exported operation declarations such as `nvme_bdev_ops`, `nvme_ns_head_ops`, namespace/device ioctl handlers, and char-device helpers.
- Sysfs integration uses declared attribute groups and attributes for controller, namespace, subsystem, and multipath objects.
- Feature modules integrate without forcing all builds to include them by using inline stubs for disabled configurations.

## Risks

- `struct nvme_request` must remain the first member of transport request-private objects. Transports that violate this break `nvme_req()` and common completion logic.
- Controller state transitions are shared across transports. Incorrect use of `nvme_change_ctrl_state()` or readiness helpers can accept I/O in teardown or fail commands during recovery.
- Conditional stubs must preserve caller expectations. A stub with the wrong signature or semantics can silently change behavior between config variants.
- Multipath namespace-head flexible arrays and SRCU-protected path lists require allocation and access discipline outside this header; structure changes can affect many call sites.
- Request command-id generation embeds a generation counter in high bits unless a quirk disables it. Lookup/completion code must agree with that encoding.
- Quirk bits are global behavioral switches. Reusing a bit or changing its meaning can affect unrelated transports and hardware.

## Test/Build Signals

- Build signal: all NVMe host transport and common files compile against this header across config combinations, especially with multipath, hwmon, auth, fault injection, and zoned support toggled.
- ABI-internal signal: transport request-private structures still place `struct nvme_request` first and command-id helpers locate requests correctly.
- State-machine signal: reset, reconnect, delete, live I/O, and nonready command paths use the declared controller states and readiness helpers consistently.
- Multipath signal: when `CONFIG_NVME_MULTIPATH` is disabled, callers build against no-op stubs and warn for ANA-capable devices rather than dereferencing absent fields.
- Feature signal: hwmon/auth/zoned callers compile to real implementations only under their config options and to safe no-op or unsupported behavior otherwise.
