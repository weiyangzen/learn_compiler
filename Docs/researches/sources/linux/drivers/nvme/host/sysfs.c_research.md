# Research: sources/linux/drivers/nvme/host/sysfs.c

## Purpose

`sysfs.c` defines the NVMe host sysfs interface for controllers, namespaces, multipath namespace heads, TLS/authentication options, and subsystems. It provides read-only identity and state attributes, write-only management triggers, writable fabrics timeout/auth/TLS controls, visibility filtering based on controller capabilities and configuration, and exported attribute-group arrays used by NVMe controller and namespace device registration.

## Important APIs/Data Structures

- Controller management attributes include `reset_controller`, `rescan_controller`, and `delete_controller`.
- Controller identity/state attributes include `model`, `serial`, `firmware_rev`, `cntlid`, `transport`, `subsysnqn`, `address`, `state`, `numa_node`, `queue_count`, `sqsize`, `hostnqn`, `hostid`, `kato`, `cntrltype`, `dctype`, and `quirks`.
- Fabrics timeout attributes include `ctrl_loss_tmo`, `reconnect_delay`, and `fast_io_fail_tmo`, backed by `struct nvmf_ctrl_options`.
- Passthrough error logging controls are split between controller admin passthrough and namespace I/O passthrough state.
- Namespace attributes include `wwid`, `uuid`, `nguid`, `eui`, `csi`, `nsid`, `metadata_bytes`, `nuse`, and optional multipath-specific attributes from elsewhere in the NVMe host code.
- Authentication attributes under `CONFIG_NVME_HOST_AUTH` expose and update DH-HMAC-CHAP host and controller secrets.
- TLS attributes under `CONFIG_NVME_TCP_TLS` expose negotiated/configured key identifiers, keyring, and TLS/concat mode for TCP controllers.
- Exported groups include `nvme_ns_attr_groups`, `nvme_dev_attrs_group`, `nvme_dev_attr_groups`, and `nvme_subsys_attrs_groups`; `nvme_dev_attrs_group` is exported with `EXPORT_SYMBOL_GPL`.

## Control Flow

Sysfs management stores are thin wrappers around core operations. Reset calls `nvme_reset_ctrl_sync()`, rescan queues a namespace scan, and delete removes its own sysfs file before calling `nvme_delete_ctrl_sync()` when the controller has started once.

Namespace identity show functions first normalize `struct device` to an `nvme_ns_head` with `dev_to_ns_head()`, supporting both multipath head disks and concrete namespace disks. `wwid_show()` prefers UUID, then NGUID, then EUI64, and finally a vendor/serial/model/nsid synthetic identifier. `uuid_show()` preserves legacy behavior by exposing NGUID if no UUID exists and warning once.

The `nuse` attribute rate-limits namespace identify commands. Multipath heads acquire `head->srcu`, select a live path with `nvme_find_path()`, identify the namespace on that path, update `head->nuse`, and release SRCU. Concrete namespaces issue identify directly through their controller.

Visibility callbacks decide which attributes should appear. Namespace visibility hides UUID/NGUID/EUI when IDs are absent and hides per-path or head-only multipath attributes on the wrong device type. Controller visibility hides delete/address/fabrics timeout/host/auth attributes when the controller ops or options do not support them. TLS visibility requires TCP transport and the relevant TLS/concat/keyring configuration.

DH-HMAC-CHAP secret stores validate the `DHHC-1:` prefix, allocate a new string, stop current authentication, parse the key, replace the active host or controller key under `dhchap_auth_mutex`, free the old key, and queue re-authentication work. TLS configured-key store accepts only `0`, requires concat mode, runs authentication negotiation/wait, and resets the controller so the TLS connection is rebuilt.

Subsystem attributes are separate from controller device attributes. They expose subsystem model, serial, firmware revision, NQN, subtype, and optional multipath I/O policy through `nvme_subsys_attrs_groups`.

## Dependencies

- NVMe host core types and helpers from `nvme.h`, including controller state, namespace heads, IDs, multipath helpers, identify, scans, resets, deletes, quirks, and subsystem fields.
- Fabrics options from `fabrics.h`, especially host NQN/ID, reconnect timers, controller-loss timeout, fast I/O fail timeout, transport string, TLS/keyring fields, and DH-CHAP secrets.
- Linux sysfs/device APIs, gendisk helpers, UUID formatting, rate limiting, key serial/keyring APIs under TLS support, and NVMe authentication helpers under host-auth support.
- Build-time feature gates: `CONFIG_NVME_MULTIPATH`, `CONFIG_NVME_HOST_AUTH`, and `CONFIG_NVME_TCP_TLS`.

## Integration Points

- Namespace device registration uses `nvme_ns_attr_groups`; multipath builds also provide `nvme_ns_mpath_attr_group`.
- Controller registration uses `nvme_dev_attr_groups`, while PCI and other transports may embed/export `nvme_dev_attrs_group` in transport-specific groups.
- Subsystem device registration uses `nvme_subsys_attrs_groups`.
- Controller operations are invoked through `ctrl->ops`, notably `get_address` and `delete_ctrl` capability checks.
- Fabrics controllers rely on writable timeout and authentication attributes to update `ctrl->opts` and trigger reconnect/reauthentication behavior.
- Namespace `nuse` reads integrate with live path selection and identify commands, so a sysfs read can issue admin commands to the controller.

## Risks

- Sysfs stores update live controller option fields with minimal serialization. Consumers of reconnect and timeout values must tolerate concurrent updates.
- Authentication secret replacement combines string allocation, key parsing, auth stop, mutex-protected key swaps, and queued work. Failure paths must not leak secrets or leave stale key pointers.
- Several attributes depend on `ctrl->opts`; visibility hides them for non-fabrics controllers, but show/store paths assume the attribute is only reachable when options exist.
- Namespace identity formatting is userspace ABI. Changing fallback order or legacy NGUID-as-UUID behavior can break persistent naming.
- `nuse` reads can perform identify commands and may return path/controller errors. Rate limiting avoids excessive admin traffic but means userspace may observe cached `nuse`.
- TLS configured-key writes reset the controller after negotiation. Incorrect validation could allow unsupported operations or unexpected resets.

## Test/Build Signals

- Build coverage should include base NVMe sysfs plus configurations with `CONFIG_NVME_MULTIPATH`, `CONFIG_NVME_HOST_AUTH`, and `CONFIG_NVME_TCP_TLS` independently enabled and disabled.
- Sysfs tests should verify attribute presence/absence for PCI, fabrics, TCP TLS, non-TCP, multipath head, concrete namespace, controllers without delete/address ops, and namespaces with missing UUID/NGUID/EUI.
- Management tests should cover reset, rescan, delete, passthrough error-log toggles, fabrics timeout writes including `off` behavior, and invalid numeric/bool input.
- Identity tests should check `wwid`, `uuid`, `nguid`, `eui`, `nsid`, `csi`, `metadata_bytes`, and subsystem attributes against known namespace/controller identify data.
- Security-sensitive tests should cover DH-CHAP secret validation/replacement, auth work queuing, TLS key display/generation paths, concat-mode requirements, and controller reset on TLS key changes.
