# Research: sources/linux/drivers/net/ethernet/apm/xgene-v2/enet.c

## Purpose
- This file provides low-level CSR access and port-level reset/initialization for the APM X-Gene Ethernet v2 driver.
- It prepares the ENET block before the MAC, descriptor rings, and PHY-driven link state are used by the netdev path.

## Important APIs/Data Structures
- `xge_wr_csr()` and `xge_rd_csr()` wrap 32-bit MMIO writes and reads through `pdata->resources.base_addr`.
- `xge_port_reset()` enables clocks, toggles reset, initializes RAM/ECC readiness, and configures coherent DMA shim bits.
- `xge_port_init()` seeds the default PHY speed, initializes the MAC, and resumes traffic through internal force-link and gate registers.

## Control Flow
- `xge_init_hw()` in `main.c` calls `xge_port_reset()` and then `xge_port_init()` during probe-time initialization.
- The reset path writes clock/reset and RAM shutdown registers, polls `BLOCK_MEM_RDY` until it equals `MEM_RDY`, and returns `-ETIMEDOUT` on failure.
- After successful reset, `xge_traffic_resume()` forces link status and resumes aggregation/RX gates before normal open enables interrupts and DMA RX.

## Dependencies
- Depends on `main.h` for `xge_pdata`, `net_device`, and sibling declarations.
- Uses register offsets and bit definitions from `enet.h` and MAC initialization from `mac.c`.
- Uses Linux MMIO helpers `iowrite32()`, `ioread32()`, and sleep/error reporting helpers.

## Integration Points
- Called by the v2 probe/hardware initialization path in `main.c`.
- Supplies the common CSR access helpers used by MAC, ring, MDIO, and ethtool modules.
- Establishes coherent DMA behavior expected by descriptor programming and buffer mappings.

## Risks
- Polling timeout or incorrect `MEM_RDY` expectations prevent probe from completing.
- Wrong base address or register offsets would corrupt unrelated device state because all v2 modules share these CSR helpers.
- Forcing link state during initialization must stay aligned with PHY link handling in `mdio.c` to avoid inconsistent MAC state.

## Test/Build Signals
- Probe failure logs `ECC init failed` when RAM readiness polling does not complete.
- Build signal is that `main.o`, `mac.o`, and `enet.o` link together through `xge_port_reset()`, `xge_port_init()`, `xge_rd_csr()`, and `xge_wr_csr()`.
