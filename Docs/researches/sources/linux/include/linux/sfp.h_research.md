# Research: sources/linux/include/linux/sfp.h

## Purpose
`sfp.h` defines SFP/QSFP module EEPROM layouts, diagnostic offsets, SFF-8024 constants, module capability representation, and the upstream bus API used between SFP socket drivers and network MAC/PHY drivers.

## Important APIs/data structures
- `struct sfp_eeprom_base`, `struct sfp_eeprom_ext`, and `struct sfp_eeprom_id` model the base and extended identification EEPROM fields as packed structures, with endian-dependent bitfields for compliance and cable capability bytes.
- `struct sfp_diag` describes diagnostic threshold and calibration fields using big-endian integer types.
- Enums define SFF-8024 physical IDs, encodings, connector types, extended compliance codes, SFP EEPROM offsets, option bits, diagnostic offsets, status bits, alarm bits, and warning bits.
- `struct sfp_module_caps` stores supported PHY interfaces, ethtool link modes, whether the module may include a PHY, and the parsed port type.
- `struct sfp_upstream_ops` defines callbacks for attach/detach, module insertion/removal, module start/stop, link up/down, and PHY connect/disconnect.
- Public SFP bus helpers include `sfp_get_module_caps()`, `sfp_select_interface()`, EEPROM accessors, upstream start/stop, signal-rate setting, bus lookup, upstream add/delete, and name lookup, with stubs when `CONFIG_SFP` is disabled.

## Control flow
An upstream MAC/PHY driver finds an `sfp_bus`, registers `sfp_upstream_ops`, and is notified as a module appears, starts, links up/down, or is removed. The SFP core parses EEPROM bytes into capability data and exposes module info and EEPROM pages to ethtool paths. When SFP support is disabled, helpers degrade to NULL, `-EOPNOTSUPP`, `PHY_INTERFACE_MODE_NA`, or no-op behavior.

## Dependencies
The header includes `linux/phy.h` and references ethtool EEPROM/modinfo structures, netlink extended ACKs, firmware nodes, PHY devices, and PHY interface/link-mode bitmap helpers.

## Integration points
This is a network subsystem bridge between SFP cage/socket management, PHY probing, MAC link-mode selection, ethtool module reporting, and firmware-node discovery. Upstream drivers use callback hooks to accept or reject modules and react to link state.

## Risks
Packed EEPROM structures and endian-dependent bitfields are layout-sensitive; incorrect compiler assumptions or byte-order handling can misinterpret module capabilities. Some capability fields are heuristic, such as `may_have_phy`. Disabled-`CONFIG_SFP` stubs can make upstream code appear to succeed in registration while no SFP functionality exists. EEPROM offsets must stay aligned with SFF specifications.

## Test/build signals
Build signals include `CONFIG_SFP=y/m/n` and network drivers using SFP. Runtime signals include EEPROM parsing for known modules, ethtool module info/eeprom reads, module insert/remove callbacks, PHY attach/detach handling, link up/down notifications, signal-rate changes, and operation on both little-endian and big-endian builds.
