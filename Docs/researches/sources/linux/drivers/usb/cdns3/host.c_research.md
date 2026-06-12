# Research: sources/linux/drivers/usb/cdns3/host.c

## Purpose
`host.c` implements the Cadence host role by registering an `xhci-hcd` child platform device and providing xHCI platform quirks for CDNS3 and CDNSP controllers.

## Important APIs/Data Structures
The exported initializer is `cdns_host_init`, which installs a `struct cdns_role_driver` into `roles[USB_ROLE_HOST]`. Internal platform data includes `xhci_plat_cdns3_xhci` with `XHCI_SKIP_PHY_INIT`, `XHCI_AVOID_BEI`, start and resume hooks, and `xhci_plat_cdnsp_xhci` with `XHCI_CDNS_SCTX_QUIRK`. `__cdns_host_init` creates the child device, resources, and xHCI private data.

## Control Flow
Starting the host role calls `cdns_drd_host_on`, allocates an `xhci-hcd` platform device, attaches Cadence xHCI resources, copies the correct `xhci_plat_priv`, applies optional runtime PM quirk, adds platform data, and registers the child. Stopping unregisters the child, frees copied private data, clears `host_dev`, and calls `cdns_drd_host_off`. Resume sets `priv->power_lost` for xHCI to react to power-loss recovery.

## Dependencies
It depends on `core.h`, `drd.h`, Linux platform-device APIs, USB HCD APIs, and xHCI internal headers. CDNS3-specific start code writes Cadence extended capability registers for power-management behavior and receive-detect quirks.

## Integration Points
`core.c` uses this file through `cdns_host_init`. `drd.c` performs the hardware role transition. The generic xHCI platform driver owns actual host controller operation after the child platform device is registered.

## Risks
The start path calls `cdns_drd_host_on` but does not check its return value, so a hardware readiness timeout may be masked before xHCI registration. `xhci_plat_data` is allocated with `kmemdup` and must be freed on all error and stop paths. Extended capability offsets are CDNS3-only and intentionally not used for CDNSP.

## Test/Build Signals
Build requires xHCI platform symbols and host Kconfig. Runtime signals include an `xhci-hcd` child appearing, host enumeration working, correct VBUS/PHY host mode, and suspend/resume preserving `power_lost` information.
