# Research: sources/linux/drivers/thunderbolt/tb.c

## Purpose

`tb.c` implements the native, software Thunderbolt/USB4 connection manager. It is independent of the NHI transport and is responsible for discovering routers below the host router, handling plug/unplug notifications, building and tearing down protocol tunnels, managing DisplayPort resources, and coordinating power-management state across suspend, runtime suspend, and resume.

The file is the behavioral center for native tunneling. PCIe, USB3, DisplayPort, and XDomain DMA paths are created through tunnel helpers, while topology state is represented through `struct tb_switch`, `struct tb_port`, `struct tb_tunnel`, and private connection-manager state stored in `struct tb_cm`.

## Important APIs and Data Structures

- `struct tb_cm` is private state allocated behind `struct tb`. It owns `tunnel_list`, the ordered `dp_resources` list, the `hotplug_active` gate, delayed unplug cleanup work, and seven USB4 DP bandwidth groups.
- `struct tb_hotplug_event` is the work item payload for both regular hotplug events and DP bandwidth allocation notifications. It carries route, port, unplug flag, and retry count.
- `tb_probe()` is the entry point for this connection manager. It allocates the domain, chooses the security level based on ACPI PCIe tunneling policy, installs `tb_cm_ops`, initializes lists and bandwidth groups, and creates platform device links where available.
- `tb_cm_ops` binds the file into the Thunderbolt domain core: `.start`, `.stop`, suspend/resume callbacks, `.handle_event`, PCIe approval/disapproval, and XDomain path approval/disconnection all point at local functions.
- DP resource management is centralized around `tb_add_dp_resources()`, `tb_remove_dp_resources()`, `tb_dp_resource_available()`, `tb_dp_resource_unavailable()`, and `tb_tunnel_dp()`.
- Bandwidth management uses `struct tb_bandwidth_group` from `tb.h` plus local helpers such as `tb_available_bandwidth()`, `tb_alloc_dp_bandwidth()`, `tb_recalc_estimated_bandwidth()`, `tb_configure_asym()`, and `tb_configure_sym()`.
- Link power and timing are coordinated through `tb_enable_clx()`, `tb_disable_clx()`, `tb_enable_tmu()`, and `tb_increase_tmu_accuracy()`.

## Control Flow

Startup begins in `tb_start()`. The root switch is allocated and configured, added to the device model, and has TMU initialized. If a reset path is requested for USB4, existing firmware-created tunnels may be avoided or reset. Otherwise, the code scans the current topology with `tb_scan_switch()`, discovers existing firmware tunnels with `tb_discover_tunnels()`, collects DP resources, creates missing USB3 tunnels, adds root DP IN resources, enters DP redrive mode if needed, emits suppressed uevents for discovered switches, and finally sets `hotplug_active`.

Scanning is recursive. `tb_scan_switch()` iterates ports and delegates to `tb_scan_port()`. A downstream null port is waited on, allocated as a new switch with `tb_switch_alloc()`, configured, added, linked to its upstream port through `tb_configure_link()`, scanned for retimers, given CL/TMU setup, configured as valid, considered for USB3 tunneling, scanned for DP resources, and then recursively scanned. If switch allocation fails with errors that can indicate another host domain, the code attempts XDomain discovery instead.

Hotplug events arrive via `tb_handle_event()`, which acknowledges control-channel plug events or notifications and queues work. `tb_handle_hotplug()` runtime-resumes the domain, validates the route and port, locks `tb->lock`, and then handles unplug, already-connected plug, xHCI connect/disconnect, null-port scan, or DP resource availability. Unplug of a router marks downstream switches unplugged, frees invalid tunnels, removes DP resources, disables TMU, unconfigures link state, removes the switch, recalculates DP estimates, and tries to rebuild alternate DP tunnels.

Tunnels are created by protocol-specific paths. `tb_tunnel_pci()` maps a free PCIe downstream adapter near the parent router, allocates/activates a PCIe tunnel, enables PCIe L1 for CL0s on Titan Ridge, connects xHCI, and links the tunnel into `tunnel_list`. `tb_tunnel_usb3()` maps USB3 adapters along the chain, releases unused upstream USB3 bandwidth when needed, calculates available bandwidth, emits low-bandwidth events, allocates/activates the tunnel, and later reclaims unused bandwidth. `tb_tunnel_one_dp()` reserves DP IN resources, attaches a bandwidth group, releases unused USB3 bandwidth, computes available bandwidth including possible asymmetric capacity, allocates the DP tunnel, and activates it, possibly asynchronously.

DP tunnel completion is handled by `tb_dp_tunnel_active()`. If active, it reads consumed bandwidth, reclaims USB3 bandwidth, may move Gen 4 links into asymmetric mode, recalculates estimated bandwidth, and increases TMU accuracy. If activation failed, the DP IN resource is removed and the tunnel is torn down.

DP bandwidth allocation notifications are routed through `TB_CFG_ERROR_DP_BW` in `tb_handle_notification()` and processed by `tb_handle_dp_bandwidth_request()`. The handler finds the DP IN tunnel, observes whether bandwidth allocation mode is enabled, reads the requested bandwidth, converts it into upstream or downstream direction, calls `tb_alloc_dp_bandwidth()`, retries briefly if the tunnel is not active yet, and updates estimated bandwidth after successful changes.

Suspend and resume paths deliberately pause hotplug. `tb_suspend_noirq()` tears down DP tunnels/resources, exits redrive, suspends switches, and clears `hotplug_active`. `tb_resume_noirq()` resumes the root, frees invalid/unplugged children, restores link and XDomain state, tears down firmware/restore-kernel tunnels discovered after hibernation, reactivates local tunnels, enters redrive, and reopens hotplug. Runtime suspend/resume performs a similar but shorter sequence and queues delayed removal cleanup after runtime resume.

## Dependencies

- Includes `tb.h`, `tb_regs.h`, and `tunnel.h`; it depends heavily on declarations from `tb.h` and register constants from `tb_regs.h`.
- Uses Linux kernel infrastructure: workqueues, delayed work, lists, mutexes, runtime PM, PCI helpers, device links, module parameters, and ACPI policy hooks.
- Tunnel construction and accounting are delegated to `tb_tunnel_*()` helpers from the tunnel layer.
- Switch, port, link-controller, USB4, retimer, XDomain, and ACPI helpers are declared in `tb.h` and implemented elsewhere in the Thunderbolt driver.
- Control-channel message decoding relies on cfg packet types and errors declared through the control channel headers included by `tb.h`.

## Integration Points

- Domain core calls the local `tb_cm_ops` callbacks for lifecycle, event handling, switch authorization, and XDomain path control.
- Userspace-visible authorization is integrated through `tb_domain_*()` policy and switch `authorized` state; discovered boot PCIe tunnels mark switches as boot-authorized before uevents are emitted.
- ACPI policy gates whether PCIe, USB3, DP, or XDomain tunneling is allowed.
- USB4 DP bandwidth allocation mode is integrated through DP adapter helpers such as `usb4_dp_port_requested_bandwidth()`, `usb4_dp_port_set_estimated_bandwidth()`, group IDs, and granularity.
- Platform PM integration includes runtime PM references for active DP tunnel endpoints, redrive mode power holds, CLx state transitions, TMU mode changes, and Apple/ACPI device links for resume ordering.
- Event integration uses `tb_cfg_ack_plug()` and `tb_cfg_ack_notification()` before deferring work to `tb->wq`.

## Risks

- Hotplug is asynchronous and gated by `hotplug_active`; missed gating or stale queued work can race with suspend, shutdown, or resume if locking discipline changes.
- DP bandwidth accounting is subtle. It combines active DP tunnel consumption, group-reserved bandwidth, USB3 reclaimed bandwidth, PCIe reservations, directionality, guard bands, and asymmetric link capacity. Small mistakes can overcommit links or falsely reject monitor configurations.
- Asymmetric link transitions temporarily disable CL states and must restore them only when appropriate. Failures in `tb_switch_set_link_width()` can leave performance or power behavior degraded.
- DP group reservation release is delayed on `system_percpu_wq`; cancellation and recalculation must remain aligned with tunnel teardown and group detach.
- Redrive mode deliberately keeps power for host DP IN adapters on affected quirks. Incorrect resource availability detection can leak or drop runtime PM references.
- Discovery suppresses uevents until boot-created tunnels are known. Changing ordering can expose unauthorized or half-configured switches to userspace.
- XDomain unplug avoids deadlock by marking `is_unplugged` before service drivers unbind. Reordering this can reintroduce lock inversions.

## Test/Build Signals

- Build coverage should include the Thunderbolt driver with native CM, USB4, ACPI enabled and disabled configurations, debugfs optional paths, and Apple/non-Apple platform conditionals.
- Useful runtime signals are kernel `tb_dbg`, `tb_port_dbg`, and `tb_tunnel_dbg` traces for scanning, tunnel activation, bandwidth estimates, link width changes, and DP bandwidth allocation requests.
- Hotplug tests should cover router plug/unplug, DP IN/OUT plug/unplug, XDomain plug/unplug, xHCI connect notifications, and unplug during runtime suspend or system suspend.
- Bandwidth tests should exercise multiple DP tunnels in one group, USB3 coexistence, allocation-mode requests that shrink and grow, rounded DP bandwidth requests, insufficient-bandwidth events, and Gen 4 symmetric/asymmetric transitions.
- PM tests should validate suspend/resume, hibernate-style firmware tunnel cleanup, runtime suspend/resume with active DP tunnels, redrive mode reference handling, and tunnel reactivation ordering.
