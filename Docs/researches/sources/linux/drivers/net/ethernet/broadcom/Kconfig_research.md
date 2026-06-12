# Research: sources/linux/drivers/net/ethernet/broadcom/Kconfig

## Purpose

This Kconfig file defines the Broadcom Ethernet vendor menu and the selectable Broadcom network drivers under `NET_VENDOR_BROADCOM`. For this work item, the most relevant entry is `CONFIG_BCMASP`, which enables the Broadcom ASP 2.0 Ethernet controller driver used by the `asp2/` sources.

## Important APIs/data structures

Kconfig symbols in this file include `NET_VENDOR_BROADCOM`, `B44`, `BCM4908_ENET`, `BCM63XX_ENET`, `BCMGENET`, `BNX2`, `CNIC`, `SB1250_MAC`, `TIGON3`, `BNX2X`, `BGMAC`, `SYSTEMPORT`, `BNXT`, `BNGE`, and `BCMASP`, plus feature sub-options like SR-IOV, DCB, flower offload, and hwmon toggles.

`BCMASP` is a tristate option named "Broadcom ASP 2.0 Ethernet support". It depends on `ARCH_BRCMSTB || COMPILE_TEST`, defaults to `ARCH_BRCMSTB`, depends on Open Firmware (`OF`), and selects `PHYLIB`, `MDIO_BCM_UNIMAC`, and `PAGE_POOL`.

## Control flow

The top-level `NET_VENDOR_BROADCOM` bool controls whether the Broadcom driver menu is visible. If enabled, individual drivers become selectable according to their dependency expressions. Selecting or auto-selecting `BCMASP` causes the Broadcom Makefile to descend into `asp2/` and build the `bcm-asp` module/object from the ASP source files.

## Dependencies

This file depends on the kernel Kconfig language and the broader networking driver Kconfig hierarchy. Driver entries express architecture, bus, subsystem, and helper-library requirements. For ASP, the direct dependencies and selects line up with a device-tree platform driver using phylib, Broadcom UniMAC MDIO, and page pool allocations.

## Integration points

`sources/linux/drivers/net/ethernet/broadcom/Makefile` consumes `CONFIG_BCMASP` to include `asp2/`. The ASP driver source uses OF match tables and platform-device APIs, so the `OF` dependency is required. `PAGE_POOL` matches the RX allocation path in `bcmasp_intf.c`; `PHYLIB` and `MDIO_BCM_UNIMAC` match PHY connection and MDIO child population in `bcmasp.c` and `bcmasp_intf.c`.

## Risks

Wrong dependencies here produce build failures or hidden runtime assumptions. For example, removing `PAGE_POOL` would break the RX page-pool API usage, and removing `OF` would not fit the platform driver's device-tree discovery. Defaulting `BCMASP` on `ARCH_BRCMSTB` means STB platform builds may get this driver automatically, so dependency accuracy matters for defconfig coverage.

## Test/build signals

Kconfig validation signals include `olddefconfig`, `menuconfig` visibility, `COMPILE_TEST` builds, and successful builds with `CONFIG_BCMASP=y` and `CONFIG_BCMASP=m`. A focused build should confirm that selecting ASP pulls in phylib, UniMAC MDIO, and page pool support and that the Broadcom Makefile emits the expected `bcm-asp` object/module.
