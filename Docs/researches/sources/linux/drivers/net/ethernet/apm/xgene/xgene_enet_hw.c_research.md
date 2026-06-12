# Research: sources/linux/drivers/net/ethernet/apm/xgene/xgene_enet_hw.c

## Purpose
- This file implements the original driver's generic GMAC hardware path, ring manager version 1 operations, indirect MAC/stat register access, MDIO/PHY support, link adjustment, flow control, and port reset/shutdown.
- It supplies the `xgene_gmac_ops`, `xgene_gport_ops`, and `xgene_ring1_ops` tables used for RGMII/X-Gene1 configurations.

## Important APIs/Data Structures
- Ring-manager helpers initialize, configure, clear, command, and measure rings through `xgene_ring1_ops`.
- Exported hardware access helpers include `xgene_enet_wr_mac()`, `xgene_enet_rd_mac()`, `xgene_enet_rd_stat()`, `xgene_ring_mgr_init()`, `xgene_enet_phy_connect()`, `xgene_enet_mdio_config()`, `xgene_enet_phy_disconnect()`, and `xgene_enet_mdio_remove()`.
- GMAC and port behavior is exported through `const struct xgene_mac_ops xgene_gmac_ops` and `const struct xgene_port_ops xgene_gport_ops`.

## Control Flow
- For RGMII modes, main setup selects GMAC ops and ring1 ops, then hardware initialization calls port reset, ring setup, MAC init, and optional MDIO/PHY configuration.
- The reset path enables clocks, resets fabric/queues, initializes ECC memory, associates ring interfaces, and prepares MAC state.
- PHY link callbacks adjust speed, flow control, and MAC enablement while open/close paths call MAC TX/RX enable/disable through the ops table.

## Dependencies
- Depends on `xgene_enet_main.h`, `xgene_enet_hw.h`, MDIO X-Gene APIs, PHYLIB, MMIO, clock/reset, and GPIO/firmware resource state provided by main.
- Shares ring and descriptor structures with `xgene_enet_main.c`.

## Integration Points
- The GMAC ops are selected by `xgene_enet_setup_ops()` for RGMII and related PHY modes.
- Ettool extended stats call `xgene_enet_rd_stat()` from this file.
- MDIO/PHY functions integrate with main probe/remove and netdev open/close link management.

## Risks
- This file mixes ring-manager programming, MAC register access, MDIO, and PHY state, so hardware sequencing regressions can have broad symptoms.
- Indirect register access requires command completion polling; timeout or address mistakes can misconfigure MAC/stat/PCS state.
- Ring manager v1 constants must remain aligned with main's ring ID and buffer-pool derivation.

## Test/Build Signals
- Build signal is availability of `xgene_gmac_ops`, `xgene_gport_ops`, and `xgene_ring1_ops` for main setup.
- Runtime signals include successful RGMII probe, MDIO registration/PHY connect, link adjustment printouts, and ethtool hardware stats reads.
