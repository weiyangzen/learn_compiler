# Research: sources/linux/drivers/thunderbolt/tb.h

## Purpose

`tb.h` is the central internal interface for the Thunderbolt/USB4 driver. It defines the driver-owned object model for domains, switches/routers, ports/adapters, retimers, NVM images, paths, bandwidth groups, connection-manager operations, and many helper predicates and declarations used across the native and firmware-managed connection managers.

The header does not implement a connection manager by itself. Instead, it supplies the shared data contracts and helper APIs that allow files such as `tb.c` to scan topology, configure ports, allocate paths, create tunnels, manage USB4 resources, interact with ACPI/debugfs, and expose switch/retimer/XDomain devices.

## Important APIs and Data Structures

- `struct tb_nvm` models active and non-active NVM storage, buffered updates, authentication state, and optional vendor operations.
- `enum tb_switch_tmu_mode` and `struct tb_switch_tmu` represent router Time Management Unit modes, including low resolution, HiFi uni/bi-directional modes, and USB4 v2 enhanced mode.
- `struct tb_switch` is the router object. It contains kernel device state, cached switch registers, port array, DMA port, TMU state, domain pointer, identity, link speed/width/generation, capability offsets, authorization/security state, runtime PM flags, credit allocation parameters, CLx state, and optional debugfs storage.
- `struct tb_bandwidth_group` groups DP IN adapters sharing the same USB4 links for dynamic isochronous bandwidth distribution.
- `struct tb_port` is the adapter/lane/protocol port object. It caches port configuration, topology links (`remote`, `xdomain`, dual-link partner), capability offsets, HopID IDAs, DP resource list linkage, credit counts, bandwidth group membership, maximum bandwidth, and redrive state.
- `struct usb4_port` and `struct tb_retimer` represent USB4 port devices and retimer devices attached to lane adapters.
- `struct tb_path_hop` and `struct tb_path` describe unidirectional path programming through hop registers, including HopIDs, ingress/egress ports, credits, PM support, activation masks, priority, and flow-control settings.
- `struct tb_cm_ops` is the virtual table between the domain core and a connection manager. It includes lifecycle callbacks, event handling, switch authorization, XDomain DMA path management, boot ACL operations, and optional USB4 switch-operation proxying.

## Control Flow

The header enables common control flow through inline helpers and macros. `tb_priv()` retrieves connection-manager private storage, which `tb.c` uses for `struct tb_cm`. `tb_upstream_port()`, `tb_is_upstream_port()`, `tb_route()`, `tb_port_at()`, `tb_route_length()`, and `tb_downstream_route()` turn router register state into topology traversal primitives.

Port type predicates such as `tb_port_is_null()`, `tb_port_is_pcie_down()`, `tb_port_is_dpin()`, and `tb_port_is_usb3_up()` let connection-manager code choose scan and tunnel behavior based on adapter type. `tb_port_has_remote()` filters for primary downstream lane adapters that actually point to a child router.

Configuration access flows through `tb_sw_read()`, `tb_sw_write()`, `tb_port_read()`, and `tb_port_write()`. These wrappers guard against unplugged switches and route requests through the control channel with the correct route, port number, config space, offset, and length.

Path traversal uses `tb_next_port_on_path()` plus macros `tb_for_each_port_on_path()` and `tb_for_each_upstream_port_on_path()`. Bandwidth code in `tb.c` depends on these to evaluate every USB4 link between two protocol adapters and to selectively transition upstream lane adapters between symmetric and asymmetric widths.

Connection-manager lifecycle is supplied by the domain core through declarations such as `tb_domain_alloc()`, `tb_domain_add()`, suspend/resume helpers, authorization helpers, and XDomain path helpers. Concrete connection managers fill `struct tb_cm_ops` and are returned by `tb_probe()` or `icm_probe()`.

## Dependencies

- Includes kernel headers for debugfs, nvmem, PCI, public Thunderbolt interfaces, UUIDs, and bitfield helpers.
- Includes `tb_regs.h` for config-space register structures, port types, link-width-related constants, and USB4 version masks.
- Includes `ctl.h` for control-channel packet types and read/write APIs used by inline config accessors.
- Includes `dma_port.h` for DMA mailbox/NVM-related port support.
- Declares interfaces implemented across other Thunderbolt driver files: switch, port, path, tunnel-adjacent helpers, DROM, link controller, USB4, retimer, XDomain, ACPI, quirks, and debugfs.

## Integration Points

- `tb.c` uses the switch/port/path models, CM ops vector, ACPI gates, CLx/TMU helpers, USB4 DP bandwidth helpers, retimer helpers, and config accessors defined here.
- ICM connection-manager code uses the same object model and the optional CM ops for boot ACLs, key challenge/approval, and USB4 operation proxying.
- Path and tunnel layers use `struct tb_path`, `struct tb_path_hop`, HopID allocation helpers, and path iteration macros.
- USB4-specific implementation files implement the declared router, port, sideband, retimer, DP bandwidth, USB3 bandwidth, PCI encapsulation, and margining functions.
- Device-model integration is exposed through declared `device_type` objects and conversion helpers such as `tb_to_switch()`, `tb_to_retimer()`, and `tb_to_usb4_port_device()`.
- ACPI and debugfs integration is conditional. When not configured, small inline stubs preserve call-site simplicity.

## Risks

- This header is a shared internal ABI. Changing fields in `struct tb_switch`, `struct tb_port`, or `struct tb_path` can break assumptions across many implementation files.
- The route helpers assume Thunderbolt route encoding based on `TB_ROUTE_SHIFT` and switch depth. Incorrect depth or route handling can select the wrong port or create invalid downstream routes.
- Inline config read/write helpers only check `is_unplugged`; callers still need locking and lifetime management for switches and ports.
- Port predicates are based on cached `config.type`. If configuration is stale after resume or unplug, higher-level code can make incorrect tunneling decisions.
- `tb_for_each_upstream_port_on_path()` uses a macro with embedded filtering control flow; misuse can be hard to read and easy to break during refactoring.
- Several declarations are conditionally stubbed for ACPI and debugfs. Callers must not depend on side effects when those subsystems are disabled.

## Test/Build Signals

- A broad Thunderbolt build is the main signal because this header is included by most driver units. Compile with USB4, ACPI, DEBUG_FS, and USB4 margining variants where possible.
- Static analysis should watch for mismatched format types in logging macros, invalid container conversions, and incorrect packed-structure use.
- Runtime topology tests should validate route helpers, upstream/downstream port selection, dual-link handling, and path iteration across root, child, and deeper routers.
- PM and hotplug tests should stress `is_unplugged` handling in inline read/write paths and lifetime management through `tb_switch_get()/put()` and `tb_domain_get()/put()`.
