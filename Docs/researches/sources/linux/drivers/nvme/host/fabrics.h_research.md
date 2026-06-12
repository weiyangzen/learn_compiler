# Research: sources/linux/drivers/nvme/host/fabrics.h

## Purpose

`fabrics.h` is the common public header for NVMe over Fabrics host code. It defines controller creation option constants, host identity and transport registration structures, option storage, small inline helpers used by transports/core code, and prototypes exported by `fabrics.c`. It is the contract between the common fabrics library, transport implementations, and the NVMe core.

## Important APIs and Data Structures

Queue and timeout defaults are defined as `NVMF_MIN_QUEUE_SIZE`, `NVMF_MAX_QUEUE_SIZE`, `NVMF_DEF_QUEUE_SIZE`, `NVMF_DEF_RECONNECT_DELAY`, `NVMF_DEF_CTRL_LOSS_TMO`, and `NVMF_DEF_FAIL_FAST_TMO`. The option bit enum declares all parseable fabrics creation options, including transport, NQN, addresses, queue counts, reconnect/keep-alive/failfast values, host identity, duplicate connect, SQ flow control, TCP digests, TOS, discovery, DH-CHAP secrets, TLS, keyring, TLS key, and secure concatenation.

`struct nvmf_host` represents the host as seen by a target. It combines a refcount, list node, Host NQN, and Host ID UUID so the implementation can preserve a one-to-one relation between Host NQN and Host ID.

`struct nvmf_ctrl_options` is the parsed controller creation state. It carries the option mask, reconnect count, transport and subsystem NQN strings, remote and local transport address fields, queue sizing, discovery/duplicate flags, KATO, host pointer, DH-CHAP secrets, TLS/keyring references, TCP digest flags, write/read/poll queue counts, TOS, and failfast timeout.

`struct nvmf_transport_ops` is the registration contract for each fabric transport. It contains the transport list node, owning module, transport name, required and allowed option masks, and the mandatory `create_ctrl()` callback that creates a transport-specific `struct nvme_ctrl` from parsed options.

The header declares fabrics APIs for property register access, subsystem reset, admin and I/O queue connect, transport register/unregister, option freeing, address formatting, reconnect policy, IP duplicate matching, queue distribution, and blk-mq queue mapping.

## Control Flow

Most control flow is in `fabrics.c`, but the inline helpers shape common decisions. `nvmf_ctlr_matches_baseopts()` rejects controllers in deleting/dead states and compares subsystem NQN, Host NQN, and Host ID before a transport performs more specific duplicate checks. `nvmf_ctrl_subsysnqn()` returns the effective subsystem NQN from the subsystem object when available, while preserving discovery-controller option NQNs.

`nvmf_complete_timed_out_request()` completes a started, incomplete request as `NVME_SC_HOST_ABORTED_CMD`, giving fabrics timeout paths a common completion helper. `nvmf_nr_io_queues()` computes the effective queue request by summing normal, write, and poll queues, each capped by online CPU count. `nvmf_get_virt_boundary()` currently returns zero and provides a fabrics-compatible `get_virt_boundary` callback shape.

## Dependencies

The header includes Linux INET address headers and depends on NVMe core declarations from included users, especially `struct nvme_ctrl`, `struct request`, `struct blk_mq_tag_set`, controller states, NVMe status codes, and `HCTX_MAX_TYPES`. It assumes transport modules statically allocate `struct nvmf_transport_ops` so module reference pinning prevents the ops storage from disappearing.

Several fields are only meaningful when optional kernel features are enabled in the implementation, such as DH-HMAC-CHAP host authentication and TCP TLS/keyring support. The header itself keeps the fields visible so common option storage remains stable for transports.

## Integration Points

Fabric transport modules include this header to declare their `nvmf_transport_ops`, validate option masks, call property/connect helpers, map queues, and free parsed options on teardown. The core NVMe code includes it for fabrics-specific controller naming and behavior such as `nvmf_ctrl_subsysnqn()` in delete logs and queue/tagset handling for fabrics controllers.

Userspace-visible option names are not defined directly here, but the enum values are consumed by `fabrics.c` token parsing and by each transport's required/allowed masks. Any new option must therefore update both this header and the parser/freeing/validation paths in `fabrics.c`, and possibly transport-specific option masks.

## Risks

The option enum is a bitmask, so adding options past the width of `unsigned` or reusing bits would break validation. Defaults and option masks must remain synchronized with parser behavior and `struct nvmf_ctrl_options` fields. Host identity fields are data-integrity sensitive because duplicate detection and target authorization depend on stable Host NQN/Host ID matching.

The inline duplicate-match helper intentionally ignores transport-specific address details; transports must add their own comparison where needed. `nvmf_complete_timed_out_request()` directly completes requests with a host-aborted status, so callers must only use it when transport resources and blk-mq state make completion legal. Queue count helpers cap each class by online CPUs, which may surprise transports if they expect raw requested counts.

## Test and Build Signals

Build signals are primarily compile-time: transports including this header must satisfy prototypes, option masks must fit their storage types, and callbacks must match the declared signatures. Runtime validation comes indirectly through `fabrics.c` parser behavior, transport registration, duplicate-connection checks, connect/reconnect flows, timed-out request handling, and queue mapping logs.

Good tests cover creation options for each enum bit, duplicate controller matching with live/deleting/dead controller states, discovery versus normal subsystem NQN selection, timeout completion behavior, queue count calculations across CPU counts and queue classes, and transport registration with required/allowed option masks.
