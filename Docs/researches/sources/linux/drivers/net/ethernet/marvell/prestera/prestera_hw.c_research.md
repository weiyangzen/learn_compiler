# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_hw.c

## Purpose

This file is the Prestera firmware command and event ABI implementation. It defines command IDs, request/response message layouts, compile-time structure size checks, command send helpers, firmware event parsing, and high-level hardware APIs for switch, port, VLAN, FDB, bridge, ACL/vTCAM, counters, SPAN, routing, LAG, policers, flood domains, and MDB entries.

## Important APIs and Data Structures

- `enum prestera_cmd_type_t` defines firmware command IDs grouped by subsystem.
- `struct prestera_msg_*` request/response/event structures define the binary firmware mailbox ABI.
- `prestera_hw_build_tests()` uses `BUILD_BUG_ON()` to lock message sizes.
- `prestera_cmd()`, `prestera_cmd_ret()`, and `prestera_cmd_ret_wait()` send commands through `sw->dev->send_req()` and validate ACK response type/status.
- Event parser table `fw_event_parsers[]` maps firmware event types to parser functions.
- `prestera_hw_switch_init()` initializes event handler lists, sends switch init, installs device receive callbacks, and stores switch capabilities.
- Port APIs include info/capability queries, MAC/PHY mode get/set, MTU, MAC address, stats, learning/flooding, bridge locking, accept-frame type, and autoneg restart.
- VLAN/FDB/bridge APIs create/delete VLANs, set port VLAN membership/PVID/STP, add/delete/flush FDB entries, and create/delete bridge IDs and bridge-port bindings.
- ACL/vTCAM APIs create/destroy vTCAMs, add/delete rules, bind/unbind ACL interfaces, and encode ACL actions.
- Counter APIs trigger/abort counter reads, fetch counter batches, allocate/release counter blocks, and clear counters.
- Routing APIs create/delete RIFs and VRs, add/delete LPM routes, create/delete NH groups, set NH entries, and fetch NH group hardware state chunks.
- SPAN, LAG, CPU-code counters, policer, flood-domain, and MDB APIs wrap their corresponding firmware commands.

## Control Flow

All command wrappers build a typed request struct, encode integers as little-endian values where the firmware ABI requires it, then call `prestera_cmd()` for no-payload responses or `prestera_cmd_ret()` for responses with data. `__prestera_cmd_ret()` writes the command type into the request, calls the device transport callback, verifies the firmware returned `PRESTERA_CMD_TYPE_ACK`, and rejects non-OK status.

Switch initialization calls `prestera_hw_build_tests()`, sends `PRESTERA_CMD_TYPE_SWITCH_INIT` with a longer timeout, stores firmware-provided switch dimensions, and installs `prestera_evt_recv()` and `prestera_pkt_recv()` callbacks on the transport device. Event receive parses a firmware event header, finds a registered event handler under RCU, parses the event payload into `struct prestera_event`, and invokes the handler. Packet receive synthesizes an RX/TX event for the registered RX/TX handler.

Variable-sized commands allocate buffers with `struct_size()`: ACL rule add allocates room for `n_act` action messages, counter get allocates room for requested stats, and flood-domain ports set allocates room for all domain ports. Routing next-hop hardware state reads chunks of `PRESTERA_MSG_CHUNK_SIZE` until the requested bitmap buffer is filled.

Event handler registration stores one handler per event type in `sw->event_handlers` using RCU list operations. Unregistration removes the handler and frees it via `kfree_rcu()`.

## Dependencies

The file depends on Linux endian helpers, Ethernet helpers, list/RCU APIs, and bridge/netdevice definitions. Prestera dependencies include core structures from `prestera.h`, ACL action and interface definitions from `prestera_acl.h`, counter stats from `prestera_counter.h`, and router hardware types from `prestera_router_hw.h`. It relies on the lower transport object in `struct prestera_device` to provide `send_req()` and to receive the callbacks assigned during switch init.

## Integration Points

- `prestera_main.c`, ethtool, switchdev, ACL, router, span, counter, and multicast code call these hardware APIs.
- `prestera_pci.c` provides the firmware mailbox transport used by `sw->dev->send_req()`.
- Devlink uses `prestera_hw_cpu_code_counters_get()` for trap/drop counters.
- Router code uses RIF/VR/LPM/NH APIs and the NH group hardware-state bitmap.
- Flower/ACL code uses vTCAM rule and counter APIs indirectly through ACL subsystem integration.

## Risks

- Firmware ABI layout is fragile. The `BUILD_BUG_ON()` checks catch compile-time layout drift but cannot catch semantic command ID or field meaning changes.
- Some request structs are declared without explicit zero initialization before use, relying on all relevant fields being assigned or firmware ignoring padding.
- `prestera_hw_nhgrp_blk_get()` uses a static response buffer, so concurrent calls would share state; callers should avoid parallel access or serialization must exist at higher layers.
- Event handler lookup supports one handler per event type; registering a second handler returns `-EEXIST`.
- RCU event handler copies allow callback invocation after lookup, but handler teardown must still be sequenced with subsystem teardown.
- Flood-domain port conversion depends on resolving LAG IDs or lower Prestera ports from netdevices; invalid topology returns errors during firmware update.

## Test and Build Signals

- Build signal includes all `BUILD_BUG_ON()` message-size assertions passing.
- Firmware integration tests should cover switch init, port capability and mode operations, stats reads, VLAN/FDB/bridge commands, vTCAM rule add/delete, counter allocation/read/release, SPAN bind/unbind, LAG member operations, router RIF/VR/LPM/NH commands, policers, flood domains, and MDB create/destroy.
- Event tests should inject or observe port link events, FDB events, and RX/TX packet notifications reaching registered handlers.
- Error-path tests should simulate non-ACK replies, failed ACK status, too-large variable responses, and transport timeouts.
