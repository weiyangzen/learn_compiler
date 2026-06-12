# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac1000_core.c

## Purpose
This file implements stmmac MAC operations for DWMAC1000/GMAC cores. It covers core initialization, PCS setup, interrupt masking/status handling, checksum offload, address and multicast filtering, flow control, PMT wake support, EEE/LPI control, debug statistics, loopback, setup of link/MDIO fields, and auxiliary PTP timestamp operations.

## Important APIs/Data Structures
`dwmac1000_ops` is the main `struct stmmac_ops` table. `dwmac1000_pcs_info` describes integrated PCS offsets for `stmmac_integrated_pcs_init()`. Public setup helpers include `dwmac1000_setup()`, `dwmac1000_get_ptptime()`, `dwmac1000_timestamp_interrupt()`, and `dwmac1000_ptp_enable()`. The implementation populates `mac_device_info` fields for filtering, link caps, speed masks, MDIO register layout, and multicast hash width.

## Control Flow
Setup assigns register base, filter sizes, link capabilities, speed/duplex encodings, and MDIO masks. Core init sets jumbo/2K frame bits based on MTU, applies `GMAC_CORE_INIT`, and masks default interrupts. Runtime callbacks update checksum offload, program perfect and hash filters from netdevice lists, set pause frame behavior, handle PMT wake modes, process MAC/MMC/PMT/LPI/PCS interrupts, and update debug counters from `GMAC_DEBUG`. PTP enable toggles auxiliary snapshot bits, waits for FIFO clear, and adjusts timestamp interrupt masking.

## Dependencies
The file depends on stmmac core structures, integrated PCS helpers, PTP helpers, ethtool-facing stats, Linux CRC/hash helpers, and `dwmac1000.h` register definitions. It uses common MAC address helpers from `dwmac_lib.c`.

## Integration Points
The generic stmmac hardware setup path selects `dwmac1000_ops` for GMAC-class cores. Platform drivers such as sun7i select `DWMAC_CORE_GMAC` to land here. PCS, EEE, PMT, multicast filtering, and PTP callbacks are invoked by stmmac netdev, phylink/PCS, ethtool, wake, and PTP subsystems.

## Risks
Filter programming must align `unicast_filter_entries` and `multicast_filter_bins` with hardware feature decoding; too many unicast addresses force promiscuous mode. PTP auxiliary snapshot support depends on platform flags and lock ordering around `ptp_lock` and `aux_ts_lock`. Interrupt status uses masked bits and read-to-clear side effects, so reordering can lose events.

## Test/Build Signals
Build signal is successful stmmac GMAC compilation. Runtime signals include link at 10/100/1000, multicast and unicast filter tests, ethtool stats for MMC/LPI/debug counters, wake-on-LAN modes, EEE enable/disable, PCS link events, and PTP external timestamp requests on capable hardware.
