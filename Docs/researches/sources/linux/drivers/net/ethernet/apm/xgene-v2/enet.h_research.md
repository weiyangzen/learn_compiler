# Research: sources/linux/drivers/net/ethernet/apm/xgene-v2/enet.h

## Purpose
- This header defines ENET block register offsets, reset/readiness constants, coherence bits, force-link controls, and the port helper prototypes for the X-Gene Ethernet v2 driver.
- It is the small hardware-register contract between `enet.c` and the rest of the v2 driver.

## Important APIs/Data Structures
- Register constants include `ENET_CLKEN`, `ENET_SRST`, `ENET_SHIM`, `CFG_MEM_RAM_SHUTDOWN`, `BLOCK_MEM_RDY`, `CFG_FORCE_LINK_STATUS_EN`, `FORCE_LINK_STATUS`, `CFG_LINK_AGGR_RESUME`, and `RX_DV_GATE_REG`.
- Status/bit constants include `MEM_RDY`, `DEVM_ARAUX_COH`, and `DEVM_AWAUX_COH`.
- Function declarations are `xge_wr_csr()`, `xge_rd_csr()`, `xge_port_reset()`, and `xge_port_init()`.

## Control Flow
- The header itself has no executable flow, but its constants drive the reset sequence in `enet.c` and the CSR access used throughout the v2 driver.
- `xge_port_reset()` callers depend on `MEM_RDY` and coherence bit definitions to decide whether the device can safely proceed to descriptor setup.

## Dependencies
- Requires the including context to provide `struct xge_pdata`, `struct net_device`, integer types, and bit macros through `main.h` and Linux headers.
- Used by `main.h`, which includes this file alongside MAC, ring, and ethtool headers.

## Integration Points
- Serves as the shared ENET register map for `enet.c`, `mac.c`, `ring.c`, `mdio.c`, and `ethtool.c` via `main.h`.
- The CSR helper prototypes are the foundation for all v2 MMIO access.

## Risks
- Register offset mistakes affect reset, DMA coherence, and link-gate behavior globally.
- The closing include-guard comment has a typo-like spelling, which is harmless to compilation but a maintenance signal.

## Test/Build Signals
- Build validation is that all v2 source files compile with these prototypes and constants through `main.h`.
- Runtime validation is successful ENET reset and probe completion without readiness timeout.
