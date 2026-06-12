# Research: sources/linux/drivers/scsi/scsi_transport_fc.c

## Purpose

`scsi_transport_fc.c` implements the Linux SCSI Fibre Channel transport class. It exposes FC host, SCSI target, remote port, and virtual port attributes through sysfs, provides transport registration for FC low-level drivers, manages FC remote-port and NPIV virtual-port lifecycles, posts FC events through SCSI netlink, tracks FPIN statistics, and wires FC BSG request queues into host and remote-port devices.

The file is not a hardware driver. It is the common transport-layer service used by FC host bus adapter drivers and FC library stacks. LLDDs provide an `fc_function_template`; this file turns those callbacks and capability flags into sysfs attributes, scan behavior, block/error-handling behavior, BSG command dispatch, and stable SCSI target binding behavior.

## Important APIs and Data Structures

The main driver-facing exported APIs are:

- `fc_attach_transport()` / `fc_release_transport()`: allocate and free an FC-specific `scsi_transport_template`, register attribute containers, and populate visible attributes according to `struct fc_function_template`.
- `fc_remove_host()`: required host teardown helper that deletes vports and rports before `scsi_remove_host()`.
- `fc_remote_port_add()`, `fc_remote_port_delete()`, and `fc_remote_port_rolechg()`: LLDD notifications for remote FC port discovery, disappearance, and role changes.
- `fc_vport_create()` and `fc_vport_terminate()`: admin or LLDD entry points for NPIV virtual port creation and deletion.
- `fc_get_event_number()`, `fc_host_post_event()`, `fc_host_post_fc_event()`, `fc_host_post_vendor_event()`, and `fc_host_fpin_rcv()`: FC event numbering, netlink event publishing, and FPIN receive handling.
- `fc_find_rport_by_wwpn()`: online remote-port lookup by WWPN.
- `fc_eh_timed_out()`, `fc_block_rport()`, `fc_block_scsi_eh()`, and `fc_eh_should_retry_cmd()`: SCSI error-handler integration for blocked or marginal FC paths.
- `scsi_is_fc_rport()`: identifies FC remote-port class devices.

Core data structures are mostly defined in included SCSI FC headers and are operated here:

- `struct fc_internal`: file-local wrapper around `struct scsi_transport_template`, the LLDD `struct fc_function_template`, and per-template private attribute arrays for SCSI target, host, rport, and vport containers.
- `struct fc_host_attrs`: per-`Scsi_Host` FC state, including FC names, port state, speed, supported FC-4s, FPIN stats, rport/vport lists, target binding mode, counters, BSG queue, default dev-loss timeout, and the FC workqueue.
- `struct fc_rport`: transport-owned remote-port object with FC identity, roles, port state, SCSI target id, timers/work items, BSG queue, optional LLDD data, FPIN stats, and device-model state.
- `struct fc_vport`: virtual FC port object with WWNs, role/type/state fields, flags, delete work, optional LLDD data, and a class device.
- `struct fc_rport_identifiers` and `struct fc_vport_identifiers`: input identity bundles passed from LLDD/admin paths when creating rports or vports.
- `struct fc_host_statistics` and `struct fc_fpin_stats`: sysfs statistics backing data. Host statistics come from LLDD callbacks; FPIN stats are incremented in this file.

The file uses macro families to generate sysfs show/store methods and attributes for host, target, rport, and vport objects. It also maintains enum-to-string lookup tables for port types, port states, vport states, target binding modes, event names, class-of-service bits, speeds, and roles.

## Control Flow

Module initialization starts in `fc_transport_init()`. It resets the atomic event sequence and registers four transport classes: `fc_host`, `fc_vports`, `fc_remote_ports`, and the SCSI target-facing `fc_transport`. `fc_transport_exit()` unregisters them.

LLDD setup begins with `fc_attach_transport(ft)`. It allocates `struct fc_internal`, attaches target/host/rport/vport attribute containers to transport classes, stores the LLDD callback template, enables SCSI-host workqueue creation for scans, and sets `user_scan` to `fc_user_scan()`. Attribute arrays are populated conditionally: callback and feature presence controls whether host stats, encryption groups, vport create/delete, issue LIP, BSG, and individual sysfs attributes appear.

When a SCSI host using this transport is initialized, `fc_host_setup()` fills host attributes with sentinel values, initializes rport and vport lists, creates the per-host FC workqueue, copies the module-level `dev_loss_tmo`, and attempts to create the FC host BSG queue. `fc_target_setup()` mirrors rport identity into SCSI target attributes when a target is under an rport; otherwise it initializes target attributes to invalid sentinel values.

Remote-port add flow is handled by `fc_remote_port_add()`. It first flushes pending FC work, then checks whether a blocked or not-present rport can be reused according to the host target-id binding policy (`WWPN`, `WWNN`, `port_id`, or no binding). If a match is found, it refreshes identity and roles, cancels dev-loss/fail-IO timers as needed, unblocks the SCSI target, queues a rescan, and restarts any BSG queue. If no active rport matches, it searches the saved binding list; if that matches, it moves the object back to the active list and applies role-change handling. Otherwise `fc_remote_port_create()` allocates a fresh rport, assigns numbers and target IDs, creates a class device, adds transport/sysfs state, creates an rport BSG queue, and queues a SCSI scan for FCP targets.

Remote-port delete flow is intentionally delayed. `fc_remote_port_delete()` marks an online or marginal rport blocked, blocks SCSI targets below it, schedules optional fast-IO-fail work, and schedules dev-loss work. `fc_timeout_fail_rport_io()` terminates I/O when `fast_io_fail_tmo` fires. `fc_timeout_deleted_rport()` handles the full dev-loss timeout: it may remove the rport entirely, preserve only a target binding in `rport_bindings`, or delete the SCSI target if the port returned without FCP target role. Final class-device cleanup runs through `fc_rport_final_delete()`, which terminates I/O, flushes pending scan/timer work, calls the LLDD dev-loss callback if needed, removes BSG, destroys the dev-loss workqueue, removes the transport device, and drops host/device references.

Vport creation is centered on `fc_vport_setup()`. It validates LLDD vport support and `max_npiv_vports`, allocates the object, inserts it on the host vport list, creates the class device, calls the LLDD `vport_create()` callback, optionally creates a symlink from the physical host device, clears the creating flag, and returns the vport. Sysfs host shortcut `vport_create` parses `WWPN:WWNN` strings and creates an enabled NPIV FCP initiator vport on channel 0. Termination uses `fc_vport_terminate()`, which calls the LLDD delete callback, removes the vport from the host list, adjusts NPIV counters, removes sysfs/transport device state, and releases the object. Sysfs `vport_delete` schedules or invokes this path.

Event flow uses `fc_host_post_fc_event()` to package an FC event in an `fc_nl_event`, populate timestamps, host number, vendor id, event code, event data, alignment padding, and multicast it on `SCSI_NL_GRP_FC_EVENTS`. `fc_host_fpin_rcv()` parses FPIN TLV descriptors, updates host and rport FPIN counters by descriptor type, and then posts either acknowledged or unacknowledged FPIN netlink events.

BSG flow is added by `fc_bsg_hostadd()` and `fc_bsg_rportadd()` if the LLDD has `bsg_request`. Host and rport dispatchers validate FC BSG message codes and required payloads before invoking the LLDD. Rport dispatch has a prep phase that rejects offline rports, returns resource pressure while a blocked rport is still waiting for fast-fail, and permits online or marginal ports. Timeout handling delegates to the LLDD `bsg_timeout()` callback when present and completes timed-out requests with I/O error if needed.

## Dependencies

The file depends on core kernel facilities: module init/exit, device model, sysfs attributes, workqueues, delayed work, spinlocks, list management, allocation, atomics, netlink SKBs, request queues, and byte-order helpers.

Its SCSI dependencies are the SCSI midlayer and transport framework: `Scsi_Host`, `scsi_target`, `scsi_cmnd`, transport classes/containers, SCSI scanning, target block/unblock/remove helpers, error-handler return values, and host reference management.

Its FC-specific dependencies come from `scsi_transport_fc.h`, `scsi_netlink_fc.h`, `scsi_bsg_fc.h`, and FC ELS UAPI definitions. These provide FC enums, roles, names, statistics layouts, BSG message structures, FPIN descriptor structures, and the LLDD callback contract.

Optional behavior is callback-driven through `struct fc_function_template`. Examples include host/rport/vport attribute getters and setters, statistics retrieval/reset, issue LIP, dev-loss callback, terminate rport I/O, vport create/delete/disable, BSG request/timeout, encryption info, and target scan disabling.

Build integration is controlled by `CONFIG_SCSI_FC_ATTRS`; `drivers/scsi/Makefile` builds `scsi_transport_fc.o` under that symbol. The SCSI Kconfig exposes this transport support and several FC drivers and libraries depend on it.

## Integration Points

LLDDs integrate by calling `fc_attach_transport()` with an `fc_function_template`, assigning the returned `scsi_transport_template` to their host template/host, and eventually calling `fc_release_transport()`. They use the exported remote-port APIs to report discovery and topology loss, and must call `fc_remove_host()` before removing the SCSI host to avoid dangling class devices.

The SCSI midlayer integrates through transport classes, SCSI target attribute setup, host/user scan redirection, `scsi_queue_work()` for rport scans, `scsi_scan_target()` under rport devices, target blocking/unblocking, and error-handler helper APIs. The file ensures FC targets are represented below rport devices rather than directly below the host.

User space integrates through sysfs and BSG. Sysfs exposes FC host attributes, target identity, remote port identity/state/timers/statistics/encryption, virtual port identity/state/control, host statistics, host `dev_loss_tmo`, target binding policy, issue LIP, and vport create/delete shortcuts. BSG exposes FC pass-through/control requests on FC host and rport devices when supported by the LLDD.

Event consumers integrate through SCSI netlink FC events. The transport sends regular FC events, vendor events, and FPIN events to the FC event multicast group with monotonically increasing event numbers.

FC fabric health integration is done through FPIN parsing. Link-integrity, delivery, peer-congestion, and congestion descriptors update host and/or rport FPIN counters, with target-role filtering for rport stats.

## Risks

Remote-port state is concurrency-sensitive. The file uses `shost->host_lock`, workqueues, delayed work cancellation, and state flags to coordinate add/delete/reappear paths. Bugs in this area can lead to stale sysfs devices, target IDs being reused incorrectly, SCSI targets staying blocked, or use-after-free around rport work items.

The dev-loss and fast-IO-fail policy is delicate. Invalid timeout combinations are rejected in sysfs, but runtime ordering still depends on delayed work cancellation and state checks. Misusing `fc_remote_port_delete()` from interrupt context or failing to call `fc_remove_host()` before host removal is explicitly dangerous.

Target-id binding has user-visible persistence semantics. Changing `tgtid_bind_type` purges saved bindings, while dev-loss timeout preserves or clears different identifiers depending on binding type. Regressions here can change `/dev` discovery stability for FC storage.

Sysfs show/store helpers call LLDD callbacks conditionally and sometimes while relying on transport state. Callback implementations must respect locking and context expectations; this file generally assumes no locks are held for exported service entry points, but some sysfs paths update shared fields directly.

FPIN parsing trusts descriptor-length relationships enough to walk TLVs but still casts descriptor payloads by tag. Any changes to descriptor structures, endian handling, or bounds checks can affect kernel robustness and statistics correctness.

BSG dispatch validates message type and payload presence but delegates command semantics to LLDDs. Queue timeout behavior can reset timers for blocked rports, abort via LLDD callback, or complete requests as I/O error, so transport state and LLDD timeout behavior must stay aligned.

Attribute-count constants (`FC_STARGET_NUM_ATTRS`, `FC_RPORT_NUM_ATTRS`, `FC_VPORT_NUM_ATTRS`, `FC_HOST_NUM_ATTRS`) must be updated when attributes are added. The file uses `BUG_ON()` after setup, so count mismatches are fatal.

## Test and Build Signals

The direct build signal is `CONFIG_SCSI_FC_ATTRS`, which adds `scsi_transport_fc.o` from `drivers/scsi/Makefile`. Kconfig dependencies show this option as the common FC transport support required by multiple FC-related drivers and libraries.

Compile coverage should include configurations with and without optional LLDD callbacks because `fc_attach_transport()` conditionally exposes sysfs groups and attributes. Important callback combinations include BSG enabled/disabled, vport support enabled/disabled, host stats enabled/disabled, rport encryption enabled/disabled, and target scan disabled.

Runtime validation should cover host attach/remove, rport add/delete/readd, dev-loss timeout, fast-IO-fail timeout, role changes into and out of FCP target, user scan routing, sysfs reads/writes for timeout and binding attributes, vport create/delete/disable, BSG command validation, BSG timeout, FPIN receive/statistics, and netlink event delivery.

Failure-path signals are especially important: allocation failure in rport/vport setup, `device_add()` failure, LLDD `vport_create()` failure, BSG queue setup failure, invalid sysfs input, missing LLDD callbacks, and blocked/offline rport BSG dispatch behavior. The source intentionally ignores BSG add errors for normal SCSI operation, but still records queue pointers for cleanup when setup succeeds.
