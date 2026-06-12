# Research: sources/linux/drivers/net/ethernet/apm/xgene/xgene_enet_xgmac.c

## Purpose
- This file implements the XGMAC/XGENET 10G-oriented hardware variant for the original X-Gene Ethernet driver.
- It provides direct and indirect CSR/PCS access, ECC/reset setup, AXGMAC initialization, station address/frame size/MSS programming, flow control, link state handling, CLE bypass, GPIO/SFP readiness support, and shutdown.

## Important APIs/Data Structures
- Exports `const struct xgene_mac_ops xgene_xgmac_ops` and `const struct xgene_port_ops xgene_xgport_ops`.
- Important helpers include indirect read/write routines, `xgene_xgmac_init()`, `xgene_xgmac_set_mss()`, `xgene_xgmac_set_frame_size()`, `xgene_enet_link_state()`, `xgene_enet_reset()`, and `xgene_enet_xgcle_bypass()`.
- PCS reset and link status helpers manage 10G PCS state and carrier transitions.

## Control Flow
- Main setup selects XGMAC ops for XGMII/default PHY modes and classifier ops for full preclassifier setup.
- Hardware initialization resets XGENET/PCS/MAC blocks, initializes ECC, configures ring interfaces, sets frame size and MAC address, and enables traffic through open.
- Delayed link work checks link status and optional SFP-ready GPIO, then updates carrier state and reschedules as needed.

## Dependencies
- Depends on `xgene_enet_main.h`, `xgene_enet_xgmac.h`, shared hardware constants, MMIO/indirect command registers, delayed work, and optional GPIO descriptor state in private data.
- Uses classifier bypass/association concepts shared with main and CLE code.

## Integration Points
- Selected by main for XGMII and high-speed X-Gene variants.
- Works with classifier/RSS initialization in `xgene_enet_cle.c` or bypass programming when appropriate.
- MSS programming supports TSO features enabled by main for XGMII mode.

## Risks
- Indirect register accesses and PCS reset polling are timeout-sensitive and can fail probe or leave link down.
- XGMAC flow control and pause thresholds differ from GMAC/SGMAC, so shared changes must preserve variant-specific constants.
- SFP GPIO readiness adds board-specific behavior that can suppress link if firmware resources are wrong.

## Test/Build Signals
- Build signal is availability of `xgene_xgmac_ops` and `xgene_xgport_ops` for main setup.
- Runtime signals include XGMII probe, 10G carrier transitions, TSO/MSS behavior, classifier or bypass routing, and MAC/stat operation.
