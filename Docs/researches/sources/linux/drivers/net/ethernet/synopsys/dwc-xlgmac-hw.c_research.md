# Research: sources/linux/drivers/net/ethernet/synopsys/dwc-xlgmac-hw.c

## Purpose
This file is the XLGMAC hardware abstraction layer. It programs MAC, MTL, DMA, RSS, VLAN, flow-control, queue, descriptor, interrupt, speed, and MMC statistics registers, and decodes RX/TX descriptor state for the netdev path.

## Important APIs/Data Structures
The exported initializer is `xlgmac_init_hw_ops()`, which fills `struct xlgmac_hw_ops`. Important callbacks include `init`, `exit`, `enable_tx`, `enable_rx`, `dev_xmit`, `dev_read`, descriptor reset/init helpers, interrupt enable/disable, checksum/VLAN/RSS/filtering controls, coalescing conversion/programming, PBL/threshold/store-forward configuration, flow control, speed selection, and MMC stat readers. It operates on `struct xlgmac_pdata`, `struct xlgmac_channel`, `struct xlgmac_ring`, `struct xlgmac_desc_data`, and `struct xlgmac_dma_desc`.

## Control Flow
Hardware init flushes TX queues, configures DMA bus/bursts/coalescing/buffer sizes/TSO/split-header/RSS, initializes descriptors, enables DMA interrupts, configures MTL scheduling/queue mapping/store-forward/thresholds/FIFOs/flow thresholds, then configures MAC address/filtering/jumbo/flow/speed/checksum/VLAN/MMC/interrupts. Transmit programming creates optional context descriptors, fills normal descriptors, sets checksum/TSO/VLAN/timestamp bits, writes ownership with barriers, advances the ring, and kicks DMA. Receive decoding checks ownership, handles context timestamp descriptors, records header length/RSS/VLAN/checksum/error metadata, and reports packet completeness. Exit performs DMA software reset and polls for completion.

## Dependencies
It depends on MMIO accessors, CRC32/bit reversal helpers, PHY speed constants, DCB priority constants, DMA barriers, and the register bit definitions in `dwc-xlgmac-reg.h`.

## Integration Points
`dwc-xlgmac-common.c` installs these ops. `dwc-xlgmac-net.c` calls them for open/stop, xmit, RX poll, feature toggles, stats, and interrupts. `dwc-xlgmac-desc.c` calls descriptor init/reset callbacks.

## Risks
This file contains many hardware magic values and ordering requirements. `xlgmac_enable_dma_interrupts()` writes `dma_ch_isr` to `DMA_CH_IER`, which appears suspicious because the computed `dma_ch_ier` is not written. `xlgmac_flush_tx_queues()` does not reread the flush bit inside its wait loop. RSS register polling can hold the mutex for long delays. TX/RX descriptor ownership barriers are critical.

## Test/Build Signals
Runtime validation requires hardware reset/init, queue bring-up, TX/RX traffic, VLAN filter/strip toggles, RSS enable/disable, checksum offload, TSO, jumbo MTU, coalescing settings, MMC stats, fatal bus error recovery, and speed configuration.
