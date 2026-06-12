# Research: sources/linux/drivers/nvme/host/fabrics.c

## Purpose

`fabrics.c` implements the common NVMe over Fabrics host library. It manages host identities, fabric transport registration, property get/set commands, controller and I/O queue connect commands, reconnect decisions, option parsing for controller creation, queue distribution/mapping helpers, and the `/dev/nvme-fabrics` misc control interface used by userspace to create fabric controllers.

## Important APIs and Data Structures

The main shared data structures are `struct nvmf_host`, `struct nvmf_ctrl_options`, and `struct nvmf_transport_ops` from `fabrics.h`. This file owns global lists for registered transports (`nvmf_transports`, protected by `nvmf_transports_rwsem`) and logical hosts (`nvmf_hosts`, protected by `nvmf_hosts_mutex`), plus `nvmf_default_host`.

Exported APIs include `nvmf_get_address()`, `nvmf_reg_read32()`, `nvmf_reg_read64()`, `nvmf_reg_write32()`, `nvmf_subsystem_reset()`, `nvmf_connect_admin_queue()`, `nvmf_connect_io_queue()`, `nvmf_should_reconnect()`, `nvmf_register_transport()`, `nvmf_unregister_transport()`, `nvmf_set_io_queues()`, `nvmf_map_queues()`, `nvmf_ip_options_match()`, and `nvmf_free_options()`.

Internal helpers include host allocation/refcounting, `nvmf_lookup_transport()`, TLS key parsing, the `opt_tokens` match table, `nvmf_parse_options()`, required/allowed option checkers, connect data/command preparation, connect error logging, and misc-device read/write operations.

## Control Flow

Module initialization creates a default host NQN/host ID, registers the `nvme-fabrics` class, creates the `ctl` device, and registers the `nvme-fabrics` misc device. Module exit deregisters the misc device and class/device, drops the default host, and checks fabrics command/data structure sizes.

Transport modules call `nvmf_register_transport()` with a static `struct nvmf_transport_ops` containing a transport name, module pointer, option masks, and `create_ctrl()` callback. User creation begins when userspace writes an option string to `/dev/nvme-fabrics`. `nvmf_dev_write()` serializes creation, copies the user buffer, and calls `nvmf_create_ctrl()`. That function allocates options, parses generic fields, requests `nvme-<transport>`, validates common required options, looks up and pins the transport module, validates transport-required and allowed options, then delegates to `ops->create_ctrl()`.

Option parsing uses comma/newline-separated tokens from `opt_tokens`. Defaults include queue size, online-CPU I/O queue count, reconnect delay, controller-loss timeout behavior, disabled failfast, default host identity, no digests, no TLS, no keyring, and transport-default TOS. Discovery controllers force zero I/O/write/poll queues and duplicate-connect behavior; non-discovery controllers default KATO if absent. Host NQN and host ID are resolved through `nvmf_host_add()`, which rejects ambiguous reuse of the same host NQN with a different host ID or the same host ID with a different host NQN.

Fabrics register access builds NVMe Fabrics property get/set commands and submits them synchronously on `ctrl->fabrics_q` with reserved tags. `nvmf_subsystem_reset()` moves the controller into reset state, writes the NSSR register through the controller ops, then schedules reset work.

Connect flow builds a fabrics connect command and `struct nvmf_connect_data` using host ID, host NQN, subsystem NQN, and controller ID. Admin connect submits on `ctrl->fabrics_q` with `cntlid` set to `0xffff`, stores the returned controller ID, and handles authentication or secure concatenation requirements. I/O connect submits on `ctrl->connect_q` for a specific queue ID and handles per-queue authentication requirements. Connect failures are decoded into targeted kernel log messages for invalid SQE/data offsets, invalid host, busy controller, format mismatch, host path errors, and authentication requirements.

Queue helpers distribute an available I/O queue count across default, read, and poll hardware context types based on requested write/read/poll queues, then map blk-mq queues with offsets suitable for shared or separated read/write queue sets.

## Dependencies

The file depends on Linux miscdevice, class/device, parser, seq_file, keyring, mutex/rwsem, module loading, and memory allocation APIs. It includes `nvme.h`, `fabrics.h`, and `<linux/nvme-keyring.h>`. TLS-specific parsing is compiled behind `CONFIG_NVME_TCP_TLS`; DH-HMAC-CHAP options are compiled behind `CONFIG_NVME_HOST_AUTH`.

Core NVMe integration is through `__nvme_submit_sync_cmd()`, `nvme_wait_reset()`, `nvme_try_sched_reset()`, `nvme_auth_negotiate()`, `nvme_auth_wait()`, controller state and queue fields, and blk-mq queue mapping. Transport-specific implementations are loaded as `nvme-<transport>` modules and must provide the `create_ctrl()` callback and option masks.

## Integration Points

Userspace integrates through `/dev/nvme-fabrics`: reading before creation prints accepted option token patterns with dummy `instance=-1,cntlid=-1`, writing creates a controller, and reading after a successful write reports `instance` and `cntlid`. Transport modules integrate by registering `nvmf_transport_ops`, accepting parsed `nvmf_ctrl_options`, and later freeing options with `nvmf_free_options()`.

The NVMe core uses these helpers for fabrics register access, connect sequencing, reconnect policy, address formatting for sysfs/uevents, and I/O queue setup. IP-based transports can use `nvmf_ip_options_match()` to identify duplicate connections by subsystem/host identity plus remote and optional local address/interface fields.

## Risks

Option parsing is security- and stability-sensitive because it accepts userspace strings and key IDs. It must keep ownership clear for duplicated strings, key references, host references, and sensitive DH-CHAP secrets. The option mask is also used for required/allowed validation, so new options must be added consistently to the enum, token table, defaults, validation masks, freeing path, and transport masks.

Host identity consistency is important for target-side host identity. `nvmf_host_add()` intentionally rejects conflicting Host NQN/Host ID pairs; relaxing this can create ambiguous host identity. Connect/authentication flow is high risk because secure concatenation, TLS, DH-CHAP, admin connect, and I/O connect have slightly different support rules and error handling. Reconnect policy must respect DNR and invalid-key failures to avoid useless or unsafe reconnect loops.

Transport registration lifetime depends on static `nvmf_transport_ops` storage and correct module pinning around `create_ctrl()`. Queue mapping changes can degrade performance or misroute poll/read/write hardware contexts if offsets and queue counts are not kept consistent with blk-mq expectations.

## Test and Build Signals

Build signals include conditional paths for TCP TLS and host authentication, `BUILD_BUG_ON()` checks for fabrics command/data structure sizes during module exit, and successful registration of the `nvme-fabrics` class/device/misc device. Runtime signals include `/dev/nvme-fabrics` read output, option parser warnings, missing/invalid transport messages, connect error decoding, authentication setup logs, queue mapping logs, and reconnect decisions.

Practical validation should cover controller creation with minimal options, required-option failures, invalid queue sizes/timeouts/NQNs/host IDs/secrets/key IDs, discovery controller option normalization, duplicate host identity rejection, transport module autoloading, admin and I/O connect success/failure, DH-CHAP and TLS guarded builds, secure concatenation rejection combinations, reconnect limit behavior, and default/read/poll queue mapping.
