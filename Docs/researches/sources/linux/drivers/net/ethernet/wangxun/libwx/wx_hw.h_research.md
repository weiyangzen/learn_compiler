# Research: sources/linux/drivers/net/ethernet/wangxun/libwx/wx_hw.h

## Purpose

This header declares the shared Wangxun libwx hardware-control API implemented by `wx_hw.c`. It gives PF/VF drivers and other libwx modules access to common MDIO, firmware, address filter, queue, RSS, VLAN, flow-control, reset, initialization, and statistics helpers.

## important APIs/data structures

- MDIO declarations cover Clause 22 and Clause 45 read/write callbacks for `struct mii_bus`.
- Firmware and EEPROM declarations include flash-load checks, driver/firmware ownership, management-presence checks, host-interface commands, PPS setup, and EEPROM read helpers.
- Receive filter declarations cover MAC address initialization, software MAC table updates, multicast vector calculation, netdev MAC changes, receive mode programming, and VLAN filter operations.
- Queue and RSS declarations cover RX enable/disable, ring enable/disable, RSS table/key storage, RSS field programming, receive configuration, full device configuration, and start/stop/reset helpers.
- Device lifecycle declarations include MSI-X count discovery, software initialization, flow control, hardware stats update, and counter clearing.

## control flow

- This file contains no executable code. It defines the callable surface that other libwx files and Wangxun drivers use to sequence hardware setup and runtime changes.
- Typical consumers call initialization helpers during probe, configuration helpers during open/reset, filter helpers from netdev operations, and stats helpers from ethtool or `ndo_get_stats64`.

## Dependencies

- Includes `<linux/phy.h>` for `struct mii_bus`; other parameter types such as `struct wx`, `struct wx_ring`, and `struct net_device` must be visible to including files.
- The declarations are tightly bound to register constants and state fields defined in `wx_type.h`, although this header does not include that file directly.

## integration points

- `wx_ethtool.c` consumes RSS, stats, WOL-adjacent, and reset-related functions through this interface.
- `wx_lib.c` consumes interrupt, RSS, feature, stats, and queue helpers.
- `wx_ptp.c` consumes `wx_set_pps` for PHC periodic output support.
- PF/VF driver netdev operations depend on this header for common callbacks such as `wx_set_mac`, `wx_set_rx_mode`, VLAN add/kill, and MTU changes.

## Risks

- Because this is a broad shared interface, signature changes affect multiple drivers and libwx modules.
- The header does not encode ordering requirements; callers must know when hardware must be stopped, reset, or flushed before invoking these helpers.
- Missing type includes in consumers can cause compile failures because several referenced structs are forward-assumed rather than declared here.

## test/build signals

- Build signal: compiling all Wangxun drivers validates the prototypes against `wx_hw.c` and callback assignments.
- Runtime signal: successful probe/open/reset plus working ethtool/netdev operations demonstrate that consumers call the hardware API in a valid order.
- Failure signal: unresolved symbols or incompatible pointer type warnings indicate drift between this shared interface and implementation/users.
