# Research: sources/linux/drivers/thunderbolt/xdomain.c

## Purpose
This file implements Thunderbolt/USB4 XDomain discovery and service support for host-to-host connections. It exchanges XDomain control packets, discovers remote UUIDs and property blocks, manages lane bonding for inter-domain links, exposes remote hosts and services on the Thunderbolt bus, allocates HopIDs and DMA paths for service drivers, and maintains local property directories advertised to remote domains.

## Important APIs and Data Structures
- Public request/response APIs: `tb_xdomain_request()` and `tb_xdomain_response()` send XDomain control packets over `tb_ctl`.
- Protocol extension APIs: `tb_register_protocol_handler()` and `tb_unregister_protocol_handler()` register non-discovery protocol callbacks by UUID.
- Service-driver APIs: `tb_register_service_driver()` and `tb_unregister_service_driver()` register `struct tb_service_driver` instances on `tb_bus_type`.
- XDomain lifecycle APIs: `tb_xdomain_alloc()`, `tb_xdomain_add()`, `tb_xdomain_remove()`, and the exported `tb_xdomain_type`.
- Lane/path APIs: `tb_xdomain_lane_bonding_enable()`, `tb_xdomain_lane_bonding_disable()`, HopID allocate/release helpers, and `tb_xdomain_enable_paths()`/`tb_xdomain_disable_paths()`.
- Lookup/property APIs: `tb_xdomain_find_by_uuid()`, `tb_xdomain_find_by_link_depth()`, `tb_xdomain_find_by_route()`, `tb_register_property_dir()`, `tb_unregister_property_dir()`, `tb_xdomain_init()`, and `tb_xdomain_exit()`.
- Core state is stored in `struct tb_xdomain`, `struct tb_service`, `struct tb_property_dir`, global `xdomain_property_dir`, generation counter `xdomain_property_block_gen`, and the local discovery-state enum.

## Control Flow
Packet I/O uses `tb_cfg_request` objects with custom match/copy callbacks. Discovery packet helpers fill `tb_xdp_header`, send UUID, property, property-changed, link-status, and link-state-change requests, and translate protocol errors to Linux errnos. Incoming discovery requests are copied into `xdomain_request_work`, processed asynchronously, and answered based on packet type and route.

The discovery state machine runs from delayed work. `INIT` queues UUID discovery unless a remote UUID is already known. `UUID` fetches or validates the remote UUID, detects loopback/intra-domain loops, then queues property-change notification and either link bonding or property fetch. Bonding states exchange link-status and link-state-change packets; the lower UUID side initiates bonding and the higher UUID side waits for the requested target width. `PROPERTIES` downloads the remote property block, parses required vendor/device/maxhop fields, registers or updates the XDomain device, and enumerates child `tb_service` devices from directory properties. `ERROR` stops handshake work.

Property registration updates the global local property directory under `xdomain_lock`, bumps the generation, and schedules properties-changed notifications for all registered XDomains. Service enumeration removes child services no longer present in the remote property directory, creates new devices with modalias attributes, and lets service drivers bind through `tb_bus_type`.

## Dependencies
The file depends on `tb.h` for Thunderbolt domain, switch, port, path, property, service, and bus definitions. It uses Linux device model, module parameters, delayed workqueues, UUID helpers, IDA allocation, runtime PM, kobject uevents, sysfs attributes, and random generation initialization. Hardware link behavior depends on port helpers such as `tb_port_unlock()`, `tb_port_get_link_speed()`, `tb_port_get_link_width()`, `tb_port_lane_bonding_enable()`, `tb_port_disable()`, and path approval/disconnect callbacks on the domain.

## Integration Points
XDomain objects are allocated by topology/connection-manager code when another host is detected on a route. Discovery packets are routed through `tb_xdomain_handle_request()`, which either schedules built-in XDomain discovery handling or dispatches to registered protocol handlers. Service drivers consume child `tb_service` devices and can publish local service directories through property-dir registration. DMA service paths are enabled through the Thunderbolt domain approval functions, using HopIDs allocated here.

## Risks
The discovery protocol is asynchronous and retry-driven, so stale routes, unplugged hosts, or delayed responses can leave work queued until error state cleanup runs. Property block parsing assumes required immediate properties exist; malformed remote properties abort enumeration. Lane bonding has multi-step cross-host coordination and can leave lane 1 disabled or port credit state stale if link-width waits fail or removal races with bonding work. Lock ordering matters: `xdomain_lock` must be taken before `xd->lock` where both are needed. Protocol handler callbacks are invoked outside the global lock, so handlers must tolerate concurrent unregister or topology changes according to their own lifetimes.

## Test/Build Signals
Build signals include successful compilation with Thunderbolt bus, property, UUID, workqueue, and PM support. Runtime signals include host-to-host connections producing `thunderbolt_xdomain` devices, sysfs attributes for vendor/device/UUID/link speed and lanes, service child devices with modalias uevents, property changes causing KOBJ_CHANGE notifications, lane bonding enabling/disabling with correct link-width updates, HopID allocation respecting local and remote max-hop limits, and DMA path enable/disable calls succeeding for XDomain services.
