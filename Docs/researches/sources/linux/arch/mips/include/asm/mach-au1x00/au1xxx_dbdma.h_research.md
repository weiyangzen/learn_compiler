# Research: sources/linux/arch/mips/include/asm/mach-au1x00/au1xxx_dbdma.h

## Purpose
This header defines the descriptor-based DMA controller used by later Alchemy parts such as the Au1550, Au1200, and Au1300. It describes global/channel register layout, descriptor formats, device ID spaces, software-side channel/device tables, and the external DBDMA API used by drivers.

## Important APIs/Data Structures
Key data structures are `dbdma_global_t`, `au1x_dma_chan_t`, `au1x_ddma_desc_t`, `dbdev_tab_t`, and `chan_tab_t`. The main APIs are `au1xxx_dbdma_chan_alloc()`, `au1xxx_dbdma_set_devwidth()`, `au1xxx_dbdma_ring_alloc()`, `au1xxx_dbdma_put_source()`, `au1xxx_dbdma_put_dest()`, `au1xxx_dbdma_get_dest()`, `au1xxx_dbdma_start()`, `stop()`, `reset()`, `chan_free()`, `dump()`, `put_dscr()`, `au1xxx_ddma_add_device()`, and `au1xxx_ddma_del_device()`.

## Control Flow
Drivers allocate a channel for a source/destination device pair, allocate or provide a descriptor ring, queue source and destination buffers, then start the engine. Hardware walks the descriptors, updates status words, and raises completion interrupts; software callbacks attached in `chan_tab_t` close the loop for upper layers.

## Dependencies
The header uses Linux scalar types, `spinlock_t`, and `dma_addr_t`, though it does not include all of those definitions directly. It also depends on the implementation files that manage device tables, descriptors, and interrupt-driven completion.

## Integration Points
It is the DMA backplane for many Alchemy peripherals: UART, PSC, SD, AES, NAND, MAC, LCD, CIM, PCI, and UDMA. It also links to protocol-specific blocks through the many `DSCR_CMD0_*` device IDs and custom-device helpers.

## Risks
This interface is powerful but complex. Descriptor validity, address alignment, width/movement fields, and coherence flags must all agree with the targeted device. Mistakes here typically lead to silent corruption or hung channels rather than clean failures, and the header’s partial include assumptions make compile-time integration somewhat brittle.

## Test/Build Signals
Build signals include successful resolution of DMA and locking types. Runtime validation is correct channel allocation, descriptor-ring execution, callback delivery, byte-residue tracking, and sustained transfers across the supported peripheral endpoints.
