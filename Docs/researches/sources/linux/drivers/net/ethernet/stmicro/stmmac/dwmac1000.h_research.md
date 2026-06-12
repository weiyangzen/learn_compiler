# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac1000.h

## Purpose
This header defines the DWMAC1000/GMAC register map, feature bits, interrupt masks, DMA operating-mode fields, flow-control thresholds, debug fields, PCS/EEE/PMT/PTP offsets, and hardware feature encodings used by the GMAC core and DMA implementations.

## Important APIs/Data Structures
Important groups include `GMAC_CONTROL`, `GMAC_FRAME_FILTER`, hash and address register helpers, interrupt status/mask bits, PMT power events, LPI control/timer offsets, PCS status fields, MAC configuration bits for jumbo frames, duplex and speed, frame filter bits, DMA bus mode and control fields, RX/TX priority and threshold enums, and PTP auxiliary timestamp registers. The `GMAC_ADDR_HIGH/LOW(reg)` helpers encode primary and extended perfect-filter address locations.

## Control Flow
The file is declarative. Its masks are consumed by DWMAC1000 control paths to initialize the core, configure checksum offload, filter multicast/unicast traffic, set pause handling, enable wake events, process host interrupts, configure EEE, decode debug status, initialize DMA bursts, select store-and-forward or thresholds, and decode hardware features.

## Dependencies
It includes `<linux/phy.h>` and local `common.h` for PHY mode and shared stmmac definitions. It assumes Linux bitfield macros and stmmac hardware feature structures in users.

## Integration Points
`dwmac1000_core.c` uses the MAC, PCS, PMT, LPI, filter, debug, and PTP definitions. `dwmac1000_dma.c` uses DMA bus/control/hardware-feature fields and flow-control thresholds. Platform glue selecting `DWMAC_CORE_GMAC` indirectly depends on these definitions via the common stmmac setup path.

## Risks
The header spans several GMAC generations and optional feature blocks; applying masks on unsupported hardware can read zero or leave features disabled. Address helper behavior changes after register 15, so unicast filter sizing must match hardware capability. Hardware feature bit decoding depends on exact field positions.

## Test/Build Signals
Build signals are successful DWMAC1000 core and DMA compilation. Runtime signals include correct link speed/duplex programming, multicast hash filtering across configured hash table widths, EEE and PMT interrupt behavior, PCS link/ANE handling, DMA feature reporting, and PTP auxiliary timestamp support where enabled.
