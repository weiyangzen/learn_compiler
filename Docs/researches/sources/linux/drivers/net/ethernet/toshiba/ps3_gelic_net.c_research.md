# Research: sources/linux/drivers/net/ethernet/toshiba/ps3_gelic_net.c

## Purpose
- Implements the core PS3 GELIC Ethernet driver: PS3 system-bus probe/remove, Ethernet netdev registration, descriptor-ring DMA setup, interrupt/NAPI RX handling, TX submission/completion, multicast filtering, ethtool link/WOL operations, and optional wireless dispatch.
- Provides the shared card-level services that the companion wireless driver reuses for open/close, TX, multicast, watchdog, driver info, and interrupt masking.

## Important APIs/Data Structures
- `struct gelic_card` owns the PS3 bus device, interrupt status/mask, VLAN IDs, TX/RX descriptor chains, NAPI state, timeout work, and the Ethernet/wireless `net_device` pointers.
- `struct gelic_descr` wraps the big-endian hardware descriptor, DMA mapping metadata, skb pointer, and software ring links.
- `ps3_gelic_driver_probe()` and `ps3_gelic_driver_remove()` bind the driver to `PS3_MATCH_ID_GELIC`, open/close the hypervisor device, create/free the PS3 DMA region, event port, IRQ, descriptor rings, and netdevs.
- `gelic_netdevice_ops` supplies `ndo_open`, `ndo_stop`, `ndo_start_xmit`, multicast setup, TX timeout handling, address validation, and optional netpoll.
- `gelic_ether_ethtool_ops` exposes driver info, link state/settings, and firmware-gated magic-packet Wake-on-LAN control.

## Control Flow
- Probe shuts down early debug GELIC use, opens the PS3 HV device, creates a DMA region, allocates an aligned card plus Ethernet netdev, reads internal VLAN IDs, installs the IRQ status indicator/event port, initializes TX/RX descriptor rings, preallocates RX skbs, registers Ethernet, and optionally probes wireless.
- `gelic_net_open()` increments the shared card user count through `gelic_card_up()`, enables interrupts/RX DMA only for the first active user, starts the netdev queue, and refreshes link carrier state.
- TX locks `card->tx_lock`, reclaims completed descriptors, selects a free descriptor, optionally inserts an internal VLAN tag, DMA maps the skb, links the descriptor into the hardware chain, and starts TX DMA if idle.
- RX IRQs mask RX interrupts and schedule NAPI; `gelic_net_poll()` repeatedly decodes descriptors, routes frames by internal VLAN ID when required, validates DMA status, passes good packets through GRO, refills descriptors, restarts RX DMA after chain-end, and re-enables RX interrupts on completion.
- Remove and timeout recovery stop DMA, release TX/RX chains and skbs, unregister netdevs, destroy PS3 event-port/indicator state, free the DMA region, and close the HV device.

## Dependencies
- Uses PS3-specific APIs from `<asm/ps3.h>`, `<asm/lv1call.h>`, firmware feature checks, PS3 system bus, event receive ports, and LV1 net control/DMA calls.
- Uses Linux netdev, NAPI, DMA mapping, ethtool, VLAN, checksum, multicast, workqueue, timer, and module infrastructure.
- Includes `ps3_gelic_net.h` for shared structures/constants and `ps3_gelic_wireless.h` for optional `CONFIG_GELIC_WIRELESS` hooks.

## Integration Points
- Registers as a PS3 system-bus driver with module alias `PS3_MODULE_ALIAS_GELIC`; runtime requires `FW_FEATURE_PS3_LV1`.
- Shares one physical GELIC card between Ethernet and wireless ports via internal VLAN tags and shared TX/RX descriptor rings.
- Dispatches wireless virtual interrupts to `gelic_wl_interrupt()` and calls `gelic_wl_driver_probe()`/`gelic_wl_driver_remove()` when wireless support is configured.
- Exposes normal netdev and ethtool entry points to the networking stack, including carrier updates on LV1 port-status interrupts.

## Risks
- Descriptor ownership, big-endian fields, memory barriers, and hardware chain termination are central correctness points; stale `next_descr_addr` or status updates can wedge DMA.
- RX unmap length uses descriptor/skb fields in several paths, so buffer-length mistakes can become DMA mapping or data corruption bugs.
- Probe failure cleanup is deep and order-sensitive across PS3 HV device state, event ports, IRQ, DMA mappings, netdev registration, and optional wireless registration.
- Internal VLAN handling rewrites TX frames and uses early RX bytes to select a netdev; firmware VLAN changes or malformed descriptors could misroute or drop traffic.
- Shared card user counting must stay balanced between Ethernet and wireless open/stop paths to avoid stopping DMA while another port is active.

## Test/Build Signals
- Build coverage requires the PS3 GELIC driver and, optionally, `CONFIG_GELIC_WIRELESS`; compile warnings around PS3 LV1 prototypes or netdev operations are meaningful.
- Probe success logs include MAC address and internal VLAN enabled/disabled status; failures mention LV1 net-control, IRQ/event-port, DMA region, descriptor, or netdev setup errors.
- Runtime signals include carrier changes on port-status interrupts, successful packet TX/RX stats, ethtool link settings/WOL behavior, and netpoll if enabled.
- Error-path signals include descriptor status warnings, RX overlength/drop logs, TX timeout restart messages, and LV1 DMA start/stop failures.
