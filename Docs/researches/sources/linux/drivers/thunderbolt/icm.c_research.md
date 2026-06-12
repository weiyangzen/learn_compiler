# Research: sources/linux/drivers/thunderbolt/icm.c

## Purpose
`icm.c` implements the firmware-backed Internal Connection Manager for Intel Thunderbolt/USB4 controllers. It talks to ICM firmware over control-channel commands, starts or resets firmware when needed, handles controller-family protocol variants, manages topology events for switches and XDomains, supports authorization/key workflows, handles runtime/system PM reconciliation, exposes boot ACL operations, and proxies selected USB4 switch operations including NVM authentication.

## Important APIs/Data Structures
- `struct icm` is the per-domain private state allocated after `struct tb`. It stores request serialization, delayed rescan work, optional upstream PCIe port/vendor capability, safe-mode state, boot ACL limits, runtime PM support, NVM upgrade capability, firmware protocol version, last async USB4 NVM auth result, RTD3 veto state, and many family-specific function pointers.
- `struct usb4_switch_nvm_auth` stores an asynchronous NVM_AUTH request/reply pair and the owning ICM pointer.
- `struct icm_notification` carries copied firmware events to the ordered domain workqueue.
- `parse_intel_vss()` and `intel_vss_is_rtd3()` inspect endpoint-name vendor-specific data for RTD3 support.
- Public entry point `icm_probe()` returns a configured `struct tb` domain or NULL when ICM is unsupported.
- Static `tb_cm_ops` tables (`icm_fr_ops`, `icm_ar_ops`, `icm_tr_ops`, `icm_icl_ops`) bind generic domain operations to family-specific implementations.

## Control Flow
Probe allocates a domain with `tb_domain_alloc()`, initializes ICM private state, selects operation functions based on PCI device ID, verifies firmware support, and returns a domain using firmware connection management. Domain add calls `icm_driver_ready()`, which starts or resets firmware if required, handles safe mode, sends driver-ready, waits until root switch config space is readable, records security/ACL/runtime-PM information, and notes USB4 proxy support for protocol version 3 or newer.

Control-channel commands flow through `icm_request()`, which serializes requests with `request_lock`, uses `tb_cfg_request_sync()` with ICM match/copy callbacks, supports multi-packet responses, and retries on timeouts. Firmware events are copied in `icm_handle_event()`, queued on `tb->wq`, and processed under `tb->lock` by dispatching to the selected family handlers.

Device-connected handlers reconcile existing switches by UUID, route, link/depth, or physical dual-link peer, remove stale switches/XDomains, allocate or update switches, fill authorization/security/link/RPM metadata, wire parent/downstream remote pointers, and call `tb_switch_add()`. XDomain handlers perform similar reconciliation and call XDomain add/remove. Disconnect handlers remove the matching switch or XDomain. Resume marks existing children unplugged, sends driver-ready again, lets firmware report survivors, and later removes still-unplugged children in delayed rescan work.

Authorization operations build family-specific ICM approve/add-key/challenge messages. XDomain path approval/disconnect uses firmware messages or NHI mailbox disconnect commands depending on family. USB4 switch operations are proxied through ICM protocol version 3; NVM_AUTH is asynchronous and later consumed by the status API.

## Dependencies
The file depends on control-channel APIs from `ctl.h`, NHI registers/mailbox helpers, Thunderbolt core/topology APIs from `tb.h`, tunnel event reporting, PCI config access, platform Apple detection, runtime PM, workqueues, delays, and family-specific ICM message definitions. It calls switch/XDomain allocation, lookup, add/remove, path and tunnel event helpers, NHI mailbox commands, and raw config reads.

## Integration Points
NHI probe code uses `icm_probe()` to choose firmware connection management. `domain.c` invokes the `tb_cm_ops` callbacks installed here for lifecycle, suspend/resume, authorization, XDomain path operations, boot ACL, USB4 operations, and event handling. `dma_test.c` and other XDomain services rely indirectly on ICM XDomain path approval. NVM upgrade code uses USB4 proxy and NVM auth status callbacks when firmware supports them.

## Risks
- The file encodes several controller-family protocol variants; wrong device-ID mapping or operation table selection can break authorization, route discovery, or PM semantics.
- Topology reconciliation removes stale switches/XDomains aggressively when UUID, route, link, or depth conflict; bugs can cause unnecessary device removal on resume or hotplug races.
- Asynchronous NVM_AUTH stores only one `last_nvm_auth`; overlapping authentications can overwrite or discard status.
- Firmware startup/reset paths use PCIe2CIO vendor registers and NHI firmware status bits; failure leaves the domain unsupported or in safe mode.
- Runtime PM and RTD3 veto handling keep/release PM references based on firmware events; missed veto-end events can hold the domain awake.
- Multi-packet ICM copying indexes by firmware packet ID and silently ignores packet IDs outside `npackets`; malformed firmware responses may lead to incomplete data with only timeout/error symptoms.

## Test/Build Signals
Build signals include successful compilation across all referenced PCI IDs, ICM message structures, control-channel APIs, and `tb_cm_ops` fields. Runtime signals include `using firmware connection manager`, successful `driver_ready`, root switch enumeration, correct `security`/boot ACL sysfs values, hotplug switch/XDomain events creating/removing devices, suspend/resume survivor cleanup, successful PCIe/XDomain tunnel activation events, and USB4 proxy/NVM auth status on protocol v3+ firmware.
