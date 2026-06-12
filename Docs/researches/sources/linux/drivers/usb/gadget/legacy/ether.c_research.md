# Research: sources/linux/drivers/usb/gadget/legacy/ether.c

## Purpose
This file implements the legacy `g_ether` Ethernet gadget. It selects between CDC ECM, CDC EEM, CDC Subset, and optional RNDIS configurations based on Kconfig, module parameters, and controller capability.

## Important APIs and Data Structures
Important state includes `device_desc`, `eth_config_driver`, optional `rndis_config_driver`, function instances for `ecm`, `eem`, `geth`, and `rndis`, string tables, `use_eem`, and OTG descriptors. Main callbacks are `eth_bind()`, `eth_do_config()`, `rndis_do_config()`, and `eth_unbind()`.

## Control Flow
Bind decides the main Ethernet function: EEM if requested, ECM if supported, otherwise CDC Subset via `geth`. It sets network queue multiplier and MAC addresses, optionally registers a shared netdev for RNDIS, borrows that netdev into the RNDIS function, assigns strings, allocates OTG descriptors, and registers configurations with RNDIS first when present. Configuration callbacks instantiate and add the selected function. Unbind releases optional RNDIS and the selected main Ethernet function.

## Dependencies
The file depends on libcomposite, networking support, `u_ether.h`, `u_ecm.h`, `u_gether.h`, `u_eem.h`, optional `u_rndis.h`/`rndis.h`, USB string and OTG helpers, and Ethernet module parameters.

## Integration Points
`USB_ETH`, `USB_ETH_RNDIS`, and `USB_ETH_EEM` control which modes are compiled and selected. The function registry provides Ethernet function implementations. Host behavior changes with descriptor IDs and configuration order, especially for Windows RNDIS compatibility.

## Risks
Protocol selection affects vendor/product IDs, device class, number of configurations, and host driver matching. RNDIS sharing requires careful netdev registration and borrowed-net semantics. The fallback to CDC Subset is necessary for controllers lacking ECM support but may have weaker host compatibility. Global function pointers and OTG descriptors must be released on all error paths.

## Test and Build Signals
Build signals include ECM-only, EEM, and RNDIS variants. Runtime signals include host network interface enumeration, correct MAC address module-parameter handling, RNDIS appearing as the first configuration when enabled, CDC Subset fallback on limited controllers, and clean unbind.
