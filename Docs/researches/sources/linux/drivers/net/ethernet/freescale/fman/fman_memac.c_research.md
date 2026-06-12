# Research: sources/linux/drivers/net/ethernet/freescale/fman/fman_memac.c

## Purpose
This file implements support for FMan mEMAC, covering 1G, 2.5G, QSGMII, and 10G-style interfaces. It programs mEMAC registers, creates PCS handles, controls optional SerDes PHYs, exposes MAC operations through `struct mac_device`, collects hardware statistics, and registers MAC interrupt callbacks with FMan.

## Important APIs/Data Structures
The public entry point is `memac_initialization()`. Internal structures include `struct memac_regs`, `struct memac_cfg`, private `struct fman_mac`, and `struct mac_addr`. Important helpers include `memac_if_mode()`, `memac_select_pcs()`, `memac_prepare()`, `memac_link_up()`, `memac_link_down()`, address hash operations, exception mapping, and statistics readers such as `memac_get_rmon_stats()`.

## Control Flow
`memac_initialization()` normalizes legacy XGMII to 10GBASE-R, installs `mac_device` callbacks, allocates private state with `memac_config()`, creates optional XFI/QSGMII/SGMII PCS objects from `pcs-handle-names`, obtains an optional SerDes PHY, populates supported phylink interfaces, adjusts capabilities for SoC quirks, sets default in-band negotiation when appropriate, and calls `memac_init()`. `memac_init()` validates callbacks, optionally resets hardware, programs the primary MAC address and base configuration, applies a revision-specific CRC-forwarding workaround, registers max frame length with FMan, allocates hash tables, and registers normal/error IRQ callbacks.

## Dependencies
The file depends on phylink, Lynx PCS creation/destruction, generic PHY/SerDes APIs, OF property parsing, fixed PHY headers via the public header, big-endian MMIO helpers, and FMan core APIs for revision, maximum frame length, and interrupt registration. It uses shared MAC exceptions and hash helpers from `fman_mac.h`.

## Integration Points
The implementation fills `struct mac_device` with phylink operations, filter management, pause handling, timestamp control, enable/disable hooks, and statistics callbacks consumed by the DPAA Ethernet layer. It integrates with FMan IRQ demultiplexing via `fman_register_intr()` and with device tree through `pcsphy-handle`, `pcs-handle-names`, `serdes`, `managed`, and machine-compatible quirks.

## Risks
PCS fallback logic preserves compatibility with older device trees but is easy to break because `err` also records whether names were missing. SerDes power sequencing in enable/disable must remain balanced. Interface support and half-duplex capabilities are adjusted by machine-compatible strings, which can miss new SoCs. Interrupt masking uses shifted mEMAC error bits, so register-bit mapping errors can silently drop events.

## Test/Build Signals
Build signals include compatibility with current phylink, Lynx PCS, and PHY APIs. Runtime signals include `FMan MEMAC` logging, successful PCS/SerDes discovery or graceful optional-SerDes absence, link-up programming for 10/100/1000/2500/10000 speeds, working pause and filter operations, valid stats reads, and no failures from reset, max-frame registration, or hash-table allocation.
