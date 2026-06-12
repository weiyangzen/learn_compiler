# Research: sources/linux/include/net/ncsi.h

## Purpose
This header defines the public Network Controller Sideband Interface hooks used by netdevices that support NCSI management channels.

## Important APIs and Data Structures
`struct ncsi_dev` stores the associated `net_device`, internal state flags, and a link-up indicator. APIs, when enabled, register/unregister an NCSI device, start/stop it, and propagate VLAN add/remove events. Disabled-config stubs return success, `NULL`, or no-op values.

## Control Flow
A driver registers its netdev with `ncsi_register_dev()`, starts NCSI management during device open/probe, mirrors VLAN changes, stops it during close, and unregisters on remove. In non-NCSI builds the same call sites compile through inline stubs.

## Dependencies
It depends on netdevice and VLAN protocol types, plus conditional `CONFIG_NET_NCSI` support.

## Integration Points
This is the integration point between Ethernet drivers and the NCSI core used for BMC/sideband network control.

## Risks
Drivers must handle `NULL` from the disabled stub or registration failure. Start/stop ordering must match netdev lifetime, and VLAN callbacks must be safe when NCSI is absent.

## Test and Build Signals
Build signals include both NCSI-enabled and disabled configurations. Runtime signals include registered NCSI devices, link-state updates, VLAN propagation, and clean stop/unregister behavior.
