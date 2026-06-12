# Research: sources/linux/drivers/net/ethernet/socionext/sni_ave.c

## Purpose
This file implements the Socionext UniPhier AVE Ethernet platform driver. It owns MAC reset/configuration, AVE descriptor SRAM programming, MDIO/PHY attachment, packet filters, NAPI RX/TX paths, ethtool controls, statistics, suspend/resume, and SoC-specific pin-mode setup.

## Important APIs/Data Structures
The netdev entry points are collected in `ave_netdev_ops`: `ave_init`, `ave_uninit`, `ave_open`, `ave_stop`, `ave_start_xmit`, `ave_ioctl`, `ave_set_rx_mode`, `ave_get_stats64`, and `ave_set_mac_address`. Ettool operations expose link settings, driver info, message level, WOL, and pause control.

Core state lives in `struct ave_private`, with MMIO base, clocks, resets, syscon pinmode data, MDIO bus, PHY, RX/TX NAPI objects, descriptor rings, software stats, and pause settings. `struct ave_desc_info` tracks a hardware descriptor memory window, producer/consumer indexes, and per-descriptor SKB metadata. `struct ave_soc_data` selects 32-bit or 64-bit descriptors, clock/reset names, and the SoC pinmode parser.

## Control Flow
`ave_probe` maps MMIO, allocates the netdev, selects descriptor format from match data, configures DMA mask, fetches clocks/resets/syscon pinmode data, creates an MDIO bus, registers NAPI, and registers the netdev. Netdev initialization enables clocks/resets, applies pinmode, performs a global MAC reset, registers the DT MDIO child, connects the PHY, configures WOL, and constrains non-RGMII PHY speed.

Opening the device requests the shared IRQ, allocates software descriptor arrays, initializes hardware descriptor memory, prepares RX buffers, starts descriptor engines, initializes packet filters and MAC address, enables RX/TX control registers and interrupts, enables NAPI, starts PHY autonegotiation, and starts the queue. TX maps one linear SKB per descriptor and sets ownership. RX NAPI consumes owned descriptors, validates `AVE_STS_OK`, applies checksum status, sends packets upward, then refills descriptors.

## Dependencies
The driver depends on platform device resources, DT properties, syscon/regmap pinmode control, clocks, resets, DMA mapping, phylib/of_mdio, NAPI, netdev/ethtool APIs, and u64 stat synchronization.

## Integration Points
Compatible strings under `of_ave_match` bind UniPhier Pro4, PXS2, LD11, LD20, PXS3, and NX1 AVE variants. The driver integrates with PHY management through an internal MDIO bus and `of_phy_get_and_connect`, with packet filtering through AVE PF registers, and with system PM through `ave_suspend`/`ave_resume`.

## Risks
Descriptor ownership semantics differ between RX and TX and are easy to invert. RX FIFO overflow handling resets hardware while preserving descriptor state, so missed suspend/permit transitions can lose packets. SoC pinmode parsing is strict and depends on `socionext,syscon-phy-mode` arguments. `ave_pfsel_start`/`stop` allow `entry == AVE_PF_SIZE` even though valid entries are indexed below the size. TX supports only linear SKB mapping in this file, so feature flags must not imply scatter-gather. Resume calls `ave_global_reset` and PHY reinit before reopening, making WOL and netif-running state important.

## Test/Build Signals
Build coverage requires the Socionext AVE Kconfig selection and OF/platform support. Useful runtime signals are probe on each compatible descriptor width, MDIO registration, PHY link speed transitions for RMII/RGMII, TX queue stop/wake, RX checksum status, RX FIFO overflow recovery, multicast/promiscuous filter programming, WOL ethtool operations, suspend/resume with an active interface, and DMA mask validation for 32-bit versus 64-bit descriptor variants.
