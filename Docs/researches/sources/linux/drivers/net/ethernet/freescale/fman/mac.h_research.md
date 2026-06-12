# Research: sources/linux/drivers/net/ethernet/freescale/fman/mac.h

## Purpose
Defines the common FMan MAC device abstraction shared by generic MAC probing, MAC-specific backends, and DPAA Ethernet integration.

## Important APIs/data structures
`struct mac_device` is central: it stores mapped MAC registers, device/resource handles, station address, two `fman_port` handles, phylink config, PHY interface, mode flags, backend callbacks, the concrete `struct fman_mac`, private data, and backing FMan/port device references. `struct dpaa_eth_data` carries `mac_device`, MAC hardware ID, and FMan hardware ID to the Ethernet device. `fman_config_to_mac()` maps phylink config back to the containing MAC.

## Control flow
The header contains callback contracts, not implementation. Generic probe fills base fields and invokes a backend, while link and netdev code later call the installed callbacks.

## Dependencies
Includes Linux device, Ethernet, PHY, phylink, and list headers plus `fman_port.h`, `fman.h`, and `fman_mac.h`.

## Integration points
Backends such as TGEC populate callbacks in this structure. `mac.c` allocates it and DPAA Ethernet receives it via `dpaa_eth_data`.

## Risks
The structure couples generic and backend layers. Callback type correctness matters because many fields accept `struct fman_mac *` while the public object is `struct mac_device`. Lifetime of FMan and port device references is tied to this object.

## Test/build signals
Compile-time signal is consistent callback signatures across all FMan MAC backends. Runtime signal is phylink callbacks successfully resolving `mac_device` through `fman_config_to_mac()`.
