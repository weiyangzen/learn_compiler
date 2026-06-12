# Research: sources/linux/drivers/net/ethernet/apm/xgene/xgene_enet_sgmac.c

## Purpose
- This file implements the SGMAC/SGMII hardware variant for the original X-Gene Ethernet driver.
- It provides SGMAC-specific CSR access, ECC/reset setup, internal PHY/TBI programming, speed configuration, flow control, link polling, MAC enable/disable, CLE bypass, and shutdown.

## Important APIs/Data Structures
- SGMAC behavior is exported through `const struct xgene_mac_ops xgene_sgmac_ops` and `const struct xgene_port_ops xgene_sgport_ops`.
- Important helpers include `xgene_sgmac_set_speed()`, `xgene_sgmii_configure()`, `xgene_sgmii_reset()`, `xgene_sgmac_init()`, `xgene_enet_reset()`, `xgene_enet_cle_bypass()`, and `xgene_enet_link_state()`.
- Internal MII helpers read/write the SGMII internal PHY registers using MAC management registers.

## Control Flow
- Main setup selects these ops for `PHY_INTERFACE_MODE_SGMII`.
- Hardware init calls port reset, ring/buffer setup, CLE bypass, and SGMAC init; link state is maintained by delayed work that polls SGMII status and updates carrier state.
- Speed setup programs RGMII/SGMII mode fields according to PHY speed, then enables or disables MAC RX/TX through ops used by open/close.

## Dependencies
- Depends on `xgene_enet_main.h`, `xgene_enet_sgmac.h`, shared hardware constants, MMIO helpers, PHY speed/link concepts, and delayed work.
- Uses ring/interface association and CLE bypass concepts shared with generic hardware paths.

## Integration Points
- Selected by main for SGMII hardware and plugged into the common netdev lifecycle through ops tables.
- The link-state work integrates hardware polling with `netif_carrier_on/off` behavior.
- CLE bypass routes packets to rings created by the main descriptor setup.

## Risks
- Internal PHY/TBI register sequences are timing and hardware sensitive; reset/autoneg mistakes break SGMII link establishment.
- Delayed link polling must be canceled during close/remove to avoid use-after-free.
- SGMAC shares some register concepts with GMAC but uses different offsets; cross-variant edits are risky.

## Test/Build Signals
- Build signal is availability of `xgene_sgmac_ops` and `xgene_sgport_ops` for main setup.
- Runtime signals include SGMII autoneg completion, carrier transitions, traffic through SGMAC, and clean shutdown.
