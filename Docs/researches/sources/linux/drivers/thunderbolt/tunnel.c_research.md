# Research: sources/linux/drivers/thunderbolt/tunnel.c

## Purpose

`tunnel.c` implements Thunderbolt tunneling for PCIe, DisplayPort, DMA/XDomain, and USB3. It allocates and discovers tunnels, initializes paths and credits, activates/deactivates hardware endpoints, manages tunnel references and events, and exposes bandwidth accounting/allocation helpers for connection management.

## Important APIs/Data Structures

- Module parameters: `dprx_timeout`, `dma_credits`, and `bw_alloc_mode` tune DP DPRX polling, DMA credit requests, and DP bandwidth allocation mode.
- Core tunnel lifecycle: `tb_tunnel_alloc()`, `tb_tunnel_get()`, `tb_tunnel_put()`, `tb_tunnel_destroy()`, `tb_tunnel_activate()`, `tb_tunnel_deactivate()`, and `tb_tunnel_is_invalid()`.
- Eventing: `tb_tunnel_event()`, `tb_tunnel_set_active()`, and `tb_tunnel_changed()` emit domain uevents with tunnel type/details.
- Public tunnel constructors/discovery: `tb_tunnel_alloc_pci()`, `tb_tunnel_discover_pci()`, `tb_tunnel_alloc_dp()`, `tb_tunnel_discover_dp()`, `tb_tunnel_alloc_dma()`, `tb_tunnel_alloc_usb3()`, and `tb_tunnel_discover_usb3()`.
- Public query/control helpers: `tb_tunnel_reserved_pci()`, `tb_tunnel_match_dma()`, `tb_tunnel_port_on_path()`, `tb_tunnel_maximum_bandwidth()`, `tb_tunnel_allocated_bandwidth()`, `tb_tunnel_alloc_bandwidth()`, `tb_tunnel_consumed_bandwidth()`, `tb_tunnel_release_unused_bandwidth()`, `tb_tunnel_reclaim_available_bandwidth()`, and `tb_tunnel_type_name()`.
- Path constants define per-protocol HopIDs, path indices, priority, and weight for PCIe, USB3, DP video/AUX, and DMA.

## Control Flow

The common lifecycle allocates a flex-array `struct tb_tunnel`, fills protocol callbacks and paths, then activates it. `tb_tunnel_activate()` deactivates any already-active paths, sets state to activating, runs optional pre-activation, activates all paths, runs optional protocol activation, and finally marks the tunnel active unless DP activation is still waiting for DPRX completion. `tb_tunnel_deactivate()` runs protocol deactivation, deactivates paths, runs post-deactivation cleanup, and sends the deactivated event.

PCIe tunnels use two paths, downstream and upstream, with HopID 8. Allocation builds both paths and initializes credits with either USB4 credit allocation budgets or legacy fixed values. Discovery follows existing enabled paths, validates that the remote endpoint is PCIe upstream and enabled, and cleans up incomplete tunnels.

DisplayPort tunnels use three paths: video out, AUX TX, and AUX RX. Pre-activation exchanges DP capabilities, may reduce bandwidth to fit max limits, disables LTTPR for Titan Ridge DP OUT, and may enable USB4 DP bandwidth allocation mode. Activation programs DP HopIDs, enables ports, and waits for or asynchronously polls DPRX completion before marking the tunnel active. DP bandwidth helpers read capability registers or USB4 bandwidth allocation mode registers to report maximum, allocated, and consumed bandwidth.

DMA tunnels can be RX-only, TX-only, or full-duplex. The constructor validates nonzero rings, allocates the requested paths between NHI and the destination null/lane port, reserves DMA credits per hop, and registers a destroy callback that releases per-port `dma_credits`. `tb_tunnel_match_dma()` matches tunnel paths against exact or wildcard transmit/receive path and ring arguments.

USB3 tunnels use two HopID-8 paths. First-hop host tunnels can pre-allocate isochronous bandwidth up to 90% of maximum USB3 link rate, report consumed bandwidth while accounting for PCIe weight, release unused allocation, and reclaim available allocation later. Discovery validates existing paths and reads current allocation for first-hop host tunnels.

## Dependencies

- Includes `<linux/delay.h>`, `<linux/slab.h>`, `<linux/list.h>`, `<linux/ktime.h>`, and `<linux/string_helpers.h>`.
- Includes local `tunnel.h` and `tb.h`.
- Depends on path APIs: `tb_path_alloc()`, `tb_path_discover()`, `tb_path_activate()`, `tb_path_deactivate()`, `tb_path_free()`, `tb_path_is_invalid()`, `tb_path_port_on_path()`, and `tb_path_for_each_hop`.
- Depends on port/protocol helpers for PCIe, DP, USB3, USB4, ACPI policy, routes, port types, bandwidth registers, and domain events.
- Uses kernel primitives: `kref`, `mutex`, flex-array allocation, delayed work, `ktime`, module parameters, string allocation, and uevents.

## Integration Points

- The connection manager calls allocation APIs when creating new tunnels and discovery APIs when adopting firmware- or boot-created tunnels.
- `tunnel.h` exposes this file's public surface to Thunderbolt domain management code.
- `test.c` directly validates many allocation and credit behaviors for PCIe, DP, DMA, and USB3 tunnels.
- ACPI policy helpers gate whether USB3, PCIe, DP, and XDomain/DMA resources are reserved in credit calculations.
- USB4-specific helpers integrate DP bandwidth allocation mode, USB3 bandwidth allocation, extended PCIe encapsulation, and link generation checks.
- `tb_tunnel_event()` reports activated, changed, deactivated, low-bandwidth, and no-bandwidth status to userspace through the Thunderbolt domain event path.

## Risks

- Credit allocation is shared between PCIe, USB3, DP, and DMA. Small changes in `tb_available_credits()` or per-protocol initialization can starve other tunnel classes or invalidate KUnit expectations.
- DP activation has asynchronous state: `-EINPROGRESS`, delayed work, reference pinning, cancellation, and callback delivery must remain balanced to avoid use-after-free or leaked tunnels.
- Discovery intentionally follows incomplete paths before validation. Cleanup paths must deactivate and free partially discovered tunnels without assuming every path exists.
- Hardware register failures during deactivation may be ignored for unplugged downstream routers; this is pragmatic but can hide partial cleanup on real hardware.
- Bandwidth calculations mix DP encoding rules, USB4 allocation mode granularity, PCIe/USB3 weights, and ACPI policy. Incorrect units or rounding can cause overcommit or false insufficient-bandwidth decisions.
- `tb_tunnel_type_name()` indexes `tb_tunnel_names` by tunnel type; invalid enum values would read out of bounds.

## Test/Build Signals

- `test.c` provides direct KUnit signals for path layout, tunnel construction, DMA matching, and credit allocation.
- Build success requires protocol helpers and register definitions from the Thunderbolt core to match the callback signatures used here.
- Runtime signals include tunnel debug logs, userspace `TUNNEL_EVENT`/`TUNNEL_DETAILS` events, successful path activation/deactivation, and bandwidth query/allocation behavior on DP and USB3 tunnels.
- Failure signals include `-ENOSPC` from credit reservation, `-ENOSR` from DP bandwidth reduction, `-EOPNOTSUPP` from unsupported bandwidth APIs, `-ENOTCONN` from inactive tunnel queries, and `-ETIMEDOUT` from DP DPRX waits.
