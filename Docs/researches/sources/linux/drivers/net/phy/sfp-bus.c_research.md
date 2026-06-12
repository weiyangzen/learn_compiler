# Research: sources/linux/drivers/net/phy/sfp-bus.c

## Purpose
This file implements the shared SFP bus object that connects an SFP socket driver with an upstream MAC, PHY, or phylink user. It parses SFP EEPROM capabilities into link modes/interfaces, manages socket/upstream registration ordering, forwards module and PHY lifecycle events, and exposes ethtool EEPROM access wrappers.

## Important APIs and data structures
`struct sfp_bus` is the internal bus object. It stores a kref, global list node, firmware node, socket ops, SFP device pointer, upstream ops/private pointer, optional module PHY, registration and start state, and parsed `struct sfp_module_caps`.

Exported APIs include `sfp_bus_find_fwnode()`, `sfp_bus_add_upstream()`, `sfp_bus_del_upstream()`, `sfp_register_socket()`, `sfp_unregister_socket()`, `sfp_get_module_caps()`, `sfp_select_interface()`, `sfp_get_module_info()`, `sfp_get_module_eeprom()`, `sfp_get_module_eeprom_by_page()`, `sfp_upstream_start()`, `sfp_upstream_stop()`, `sfp_upstream_set_signal_rate()`, `sfp_add_phy()`, `sfp_remove_phy()`, `sfp_link_up()`, `sfp_link_down()`, `sfp_module_insert()`, `sfp_module_remove()`, `sfp_module_start()`, and `sfp_module_stop()`.

Parsing helpers include `sfp_module_parse_support()`, `sfp_module_parse_port()`, `sfp_module_parse_may_have_phy()`, and `sfp_init_module()`.

## Control flow
The bus is keyed by the SFP socket firmware node and held in a global `sfp_buses` list guarded by `sfp_mutex`. `sfp_bus_find_fwnode()` reads the parent's `sfp` firmware reference, validates availability, and returns a referenced bus.

Socket and upstream sides may appear in either order. `sfp_register_socket()` stores socket state and, if upstream ops already exist, calls `sfp_register_bus()`. `sfp_bus_add_upstream()` stores upstream state, takes an extra reference, and, if a socket already exists, also calls `sfp_register_bus()`. Registration links both sides by optionally forcing link down, connecting a discovered module PHY, attaching the socket, starting it if the upstream had already started, and notifying upstream attach. Unregistration reverses these steps.

Module insertion calls `sfp_init_module()` to clear and repopulate module capabilities from EEPROM and optional quirks, then forwards the event to upstream `module_insert`. Link mode parsing derives ethtool modes and possible `phy_interface_t` values from connector, compliance codes, bitrate windows, fibre-channel fields, copper-cable flags, and extended compliance codes. `sfp_select_interface()` chooses the highest-priority interface implied by a link-mode mask.

## Dependencies
The file depends on phylink link-mode helpers, firmware-node property APIs, RTNL locking, krefs, mutex/list primitives, ethtool module structures, and declarations from `sfp.h`.

## Integration points
The bus is the contract between `sfp.c` socket code and upstream network drivers using `struct sfp_upstream_ops`. It forwards module insertion/removal, module start/stop, PHY attach/detach, link up/down, signal-rate selection, and EEPROM reads. It also provides parsed capabilities consumed by phylink or MAC drivers.

## Risks
Registration ordering and lifetime are subtle because socket and upstream drivers can probe and remove independently. The code assumes `bus->upstream_ops` is valid during some registration paths, so incomplete upstream registration would be dangerous. Capability parsing relies on inconsistent vendor EEPROM data and may need quirks for misreported modules. RTNL locking is required around mutable bus links and returned socket names.

## Test and build signals
Build signals are successful compilation with phylink and SFP support. Runtime signals include correct behavior when upstream probes before or after the SFP socket, accurate ethtool link-mode reporting for inserted modules, successful EEPROM reads, clean module insertion/removal logs, correct connection of copper SFP PHYs, and no use-after-free or reference leaks during repeated bind/unbind cycles.
