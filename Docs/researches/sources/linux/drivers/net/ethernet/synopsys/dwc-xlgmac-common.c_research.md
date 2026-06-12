# Research: sources/linux/drivers/net/ethernet/synopsys/dwc-xlgmac-common.c

## Purpose
This file provides the XLGMAC core probe/remove logic, default private-data initialization, hardware feature discovery, debug descriptor/SKB dumps, and module metadata.

## Important APIs/Data Structures
Exported APIs include `xlgmac_drv_probe()`, `xlgmac_drv_remove()`, `xlgmac_dump_tx_desc()`, `xlgmac_dump_rx_desc()`, `xlgmac_print_pkt()`, `xlgmac_get_all_hw_features()`, and `xlgmac_print_all_hw_features()`. It initializes `struct xlgmac_pdata`, `struct xlgmac_hw_features`, and function-pointer tables in `struct xlgmac_hw_ops` and `struct xlgmac_desc_ops`.

## Control Flow
Bus glue passes resources to `xlgmac_drv_probe()`. The function allocates a multiqueue netdev, stores device/resource pointers, initializes the RSS mutex and message level, then calls `xlgmac_init()`. Initialization sets defaults, assigns IRQ/base/MAC, initializes ops, resets hardware, reads hardware feature registers, sets DMA mask, chooses TX/RX queue/ring counts, initializes RSS key/table/options, installs netdev/ethtool ops, advertises features, and seeds coalescing values. Probe then registers the netdev. Remove unregisters and frees it.

## Dependencies
It depends on the shared `dwc-xlgmac.h` contract, hardware register macros, DMA mask APIs, netdev multiqueue setup, RSS helpers, and module parameter support.

## Integration Points
`dwc-xlgmac-pci.c` calls probe/remove. Netdev and ethtool ops come from `dwc-xlgmac-net.c` and `dwc-xlgmac-ethtool.c`; descriptor and hardware ops are initialized from `dwc-xlgmac-desc.c` and `dwc-xlgmac-hw.c`.

## Risks
The MAC address is a hard-coded test address rather than firmware, NVMEM, or platform data. Hardware reset errors during init are not checked. Queue count calculations depend on hardware feature registers being sane.

## Test/Build Signals
Build must link all XLGMAC core objects. Runtime signs include netdev registration, printed hardware feature inventory, valid DMA mask setup, queue count setup, and successful remove.
