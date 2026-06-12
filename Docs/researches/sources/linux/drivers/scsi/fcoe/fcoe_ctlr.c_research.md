# Research: sources/linux/drivers/scsi/fcoe/fcoe_ctlr.c

## Purpose

`fcoe_ctlr.c` implements the libfcoe FIP controller: FIP discovery, FCF tracking and selection, FIP-encapsulated ELS handling, link-up/link-down state transitions, FLOGI retry, keep-alives, Clear Virtual Link handling, VN2VN negotiation and discovery, VLAN discovery responses, WWN generation, and libfc configuration glue.

## Important APIs/Data Structures

- Exported controller APIs: `fcoe_ctlr_init()`, `fcoe_ctlr_destroy()`, `fcoe_ctlr_link_up()`, `fcoe_ctlr_link_down()`, `fcoe_ctlr_els_send()`, `fcoe_ctlr_recv()`, `fcoe_ctlr_recv_flogi()`, `fcoe_wwn_from_mac()`, `fcoe_libfc_config()`, `fcoe_fcf_get_selected()`, and `fcoe_ctlr_set_fip_mode()`.
- Core state is held in `struct fcoe_ctlr`: FIP state/mode, timers, work items, FCF list, selected FCF, FLOGI request tracking, MAC addresses, priority, queue, and callbacks supplied by the low-level driver.
- `struct fcoe_fcf` represents discovered Fibre Channel Forwarders, including fabric/switch identity, FC-MAP, MACs, priority, flags, keep-alive period, last advertisement time, and optional sysfs device linkage.
- `struct fcoe_rport` extends libfc rport data for VN2VN peers with MAC addresses, FCoE length, flags, beacon time, and login retry count.
- Internal workers and timers include `fcoe_ctlr_timer_work()`, `fcoe_ctlr_recv_work()`, `fcoe_ctlr_timeout()`, and VN2VN-specific timer handling.

## Control Flow

Initialization sets state to `FIP_ST_LINK_WAIT`, records the requested mode, initializes locks/lists/timer/work, and prepares the receive queue. Link-up moves the controller into non-FIP, auto/fabric FIP, or VN2VN negotiation depending on mode, then starts libfc link-up and sends solicitations or VN probes. Link-down resets FCF state, timers, MAC mapping, and FLOGI tracking, returns to `LINK_WAIT`, and notifies libfc when an active link dropped.

FIP receive enters through `fcoe_ctlr_recv()`, which queues skb work. `fcoe_ctlr_recv_work()` drains packets into `fcoe_ctlr_recv_handler()`, which validates destination MAC, version, descriptor length, and current state, then dispatches to advertisement, FIP ELS, Clear Virtual Link, VN2VN, or VLAN handlers. Advertisements are parsed with required descriptor checks, added to the FCF list and sysfs when new, refreshed when known, and used to schedule selection. Timer work ages FCFs, selects a usable FCF after the start delay, sends pending FLOGI, sends controller/port keep-alives, and resets libfc when a selected FCF disappears.

ELS transmit runs through `fcoe_ctlr_els_send()`. In FIP mode it captures FLOGI requests, schedules work for mutex-safe encapsulation, wraps selected ELS frames in FIP descriptors, and sends through the controller's `send` callback. FLOGI replies are parsed to learn granted MAC addresses and selected FCF changes; non-FIP FLOGI snooping switches auto mode into non-FIP when appropriate.

VN2VN mode uses a separate state machine: choose/probe a port ID, respond to collisions, send claims, add peers from claim notifications/replies, age peers by beacon time, and hook libfc discovery callbacks to create and log in rports.

## Dependencies

The file depends on kernel timers, workqueues, skb queues, netdevice Ethernet helpers, VLAN tag helpers, and synchronization primitives. It uses FC/FIP/FCoE protocol headers and constants, libfc local-port/exchange/discovery/rport APIs, fcoe sysfs helpers for controller/FCF device publication, and low-level-driver callbacks embedded in `struct fcoe_ctlr` for packet send, source-MAC update, and source-MAC lookup.

## Integration Points

- Called by `fcoe.c` for software FCoE and by other libfcoe users that supply their own low-level transport callbacks.
- Publishes and removes FCFs through `fcoe_fcf_device_add()`/`fcoe_fcf_device_delete()` when a `fcoe_ctlr_device` exists.
- Configures libfc through `fcoe_libfc_config()` and swaps discovery behavior when FIP mode changes to or from VN2VN.
- Receives FIP frames from packet handlers and sends FIP frames through the low-level `send` callback.
- Supplies sysfs getters/setters for selected FCF and FIP mode.

## Risks

- FIP frame parsing is descriptor-length and descriptor-order sensitive; mistakes can cause invalid memory access or acceptance of malformed discovery/ELS/CVL frames.
- State transitions span mutex, spinlock, timer, and workqueue contexts; deadlocks or missed cancellation could race with teardown or link changes.
- FCF selection requires consistent fabric name, VFID, and FC-MAP; conflicting advertisements intentionally prevent selection, which may look like link failure.
- FLOGI retry retains and clones skb state; incorrect ownership handling would leak or double-free packets.
- VN2VN port-ID collision logic and random retry timing are subtle and can affect peer discovery stability.
- Some paths intentionally support users that do not allocate sysfs controller devices, so sysfs linkage must remain optional.

## Test/Build Signals

- Build signals include exported symbol compatibility with libfcoe users and correct protocol structure sizes.
- Runtime testing should exercise fabric FIP discovery, non-FIP fallback, FLOGI/FDISC/LOGO encapsulation, FCF advertisement loss, keep-alive scheduling, Clear Virtual Link resets, and controller destruction while receive/timer work is pending.
- VN2VN tests should cover port-ID collision, claim notify/reply, beacon aging, discovery start/stop, and VLAN filtering.
