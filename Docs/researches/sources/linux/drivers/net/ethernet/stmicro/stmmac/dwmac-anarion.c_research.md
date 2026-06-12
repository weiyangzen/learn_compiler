# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-anarion.c

## Purpose
This file is the Adaptrum Anarion DWMAC platform glue layer. It configures an external GMAC control block around the common STMMAC platform driver.

## Important APIs/Data Structures
`struct anarion_gmac` stores the control-block MMIO base and selected PHY interface bits. Local helpers `gmac_read_reg` and `gmac_write_reg` access the control block. `anarion_gmac_init` and `anarion_gmac_exit` are installed into `plat_stmmacenet_data` as board-specific init/exit callbacks.

## Control Flow
Probe obtains standard STMMAC resources, parses common DT stmmac configuration, maps a second resource for the Anarion control block, validates that the PHY interface is RGMII, installs init/exit callbacks and private data, then calls `devm_stmmac_pltfr_probe`. Init asserts reset, programs the software interface-select field, and releases reset. Exit asserts reset.

## Dependencies
The file depends on platform resources, DT matching, MMIO access, common STMMAC platform parsing/probing, and PHY interface helpers.

## Integration Points
The compatible string is `adaptrum,anarion-gmac`. The glue wraps `stmmac_platform.h` and feeds `plat_dat` to the shared STMMAC platform core.

## Risks
Only RGMII modes are accepted; DT using RMII/SGMII will fail probe. The second MMIO resource is mandatory and must match the control block layout. Reset sequencing is minimal and lacks polling, so hardware requiring delay/ack handling would need changes.

## Test/Build Signals
Build with `CONFIG_DWMAC_ANARION`. Runtime tests should verify probe with a valid second resource, rejection of unsupported PHY modes, reset assert/deassert behavior, and successful common STMMAC netdev registration.
