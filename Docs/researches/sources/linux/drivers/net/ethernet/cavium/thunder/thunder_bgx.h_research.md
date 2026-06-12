# Research: sources/linux/drivers/net/ethernet/cavium/thunder/thunder_bgx.h

## Purpose
This header is the shared BGX/RGX interface and register map for the Cavium Thunder Ethernet stack. It defines PCI IDs, platform limits, BGX/LMAC register offsets and bit masks, MSI-X vector layout, multicast mode bits, exported BGX/XCV function prototypes, BGX statistics sizing, and LMAC mode identifiers.

## Important APIs/Data Structures
- PCI and subsystem IDs identify Thunder BGX and RGX devices across 88xx, 81xx, and 83xx variants.
- Limit constants define maximum BGXs, LMACs, channels, destination MAC filters, frame size, and pause time.
- Register offsets cover CMR, SPU, SMU, GMP/PCS/GMI, and MSI-X areas used by `thunder_bgx.c`.
- Interrupt constants define BGX MSI-X vector counts, vector offsets, interrupt block IDs, and link interrupt bits.
- Multicast control bits `BGX_XCAST_BCAST_ACCEPT`, `BGX_XCAST_MCAST_ACCEPT`, and `BGX_XCAST_MCAST_FILTER` are consumed by VF multicast mode code through PF/BGX operations.
- `struct bgx_stats` carries fixed RX and TX counter arrays sized by `BGX_RX_STATS_COUNT` and `BGX_TX_STATS_COUNT`.
- `enum LMAC_TYPE` names the supported physical interface modes, including SGMII, XAUI, RXAUI, XFI, XLAUI, KR, RGMII, QSGMII, and invalid.

## Control Flow
There is no executable control flow in the header. It establishes the register and API contract used when `thunder_bgx.c` probes hardware, configures LMAC modes, manages link state, and services requests from NIC PF/VF code. XCV prototypes expose RGX support functions implemented in `thunder_xcv.c`.

## Dependencies
- Kernel integer, bool, and bit macros through including C files.
- `thunder_bgx.c` uses the register and mode definitions directly.
- NIC PF/VF code includes the exported function prototypes and statistics/multicast constants.
- `thunder_xcv.c` implements the XCV prototypes declared here.

## Integration Points
- BGX exported functions are the MAC-side control plane used by the Thunder NIC stack.
- Register constants in this header must match the hardware blocks programmed in `thunder_bgx.c`.
- `BGX_RX_STATS_COUNT`, `BGX_TX_STATS_COUNT`, and `struct bgx_stats` align with mailbox-driven BGX stats collection in NIC VF code.
- Multicast mode constants are used by VF RX mode work to request broadcast, all-multicast, or CAM-filtered multicast behavior.

## Risks
- Register offsets and bit masks are hardware ABI values; incorrect edits can break link bring-up, filtering, pause, timestamping, or stats reads.
- Some enum values intentionally alias related modes, such as XAUI/DXAUI and XFI/10G_KR; consumers must consider training flags or context when presenting modes.
- The header declares exported APIs but not locking or lifetime rules for BGX instances, so callers must rely on driver probe/remove ordering.
- Stats array sizes must stay synchronized with the registers read by `bgx_get_rx_stats` and `bgx_get_tx_stats`.

## Test/Build Signals
- Build coverage comes from compiling `thunder_bgx.c`, `thunder_xcv.c`, and the NIC code that includes this header.
- Runtime validation should show correct BGX PCI ID matching, register programming by mode, multicast mode changes, timestamping toggles, PFC controls, loopback changes, and stats collection through the exported APIs.
