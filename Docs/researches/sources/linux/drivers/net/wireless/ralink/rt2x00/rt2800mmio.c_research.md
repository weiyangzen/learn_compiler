# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2800mmio.c

## Purpose
`rt2800mmio.c` implements shared MMIO support for RT2800 PCI/SoC devices. It handles DMA ring descriptors, interrupt acknowledgement and masking, tasklets, TX status FIFO collection, queue start/stop/kick/flush, ring register initialization, and MMIO-specific radio enable setup.

## Important APIs/Data Structures
Exported APIs include `rt2800mmio_get_dma_done()`, `rt2800mmio_get_txwi()`, `rt2800mmio_write_tx_desc()`, `rt2800mmio_fill_rxdone()`, interrupt/tasklet handlers, queue handlers, entry state/clear helpers, `rt2800mmio_init_queues()`, `rt2800mmio_init_registers()`, `rt2800mmio_enable_radio()`, and `rt2800mmio_probe_hw()`. It operates on `struct data_queue`, `struct queue_entry`, `struct queue_entry_priv_mmio`, `struct skb_frame_desc`, and `struct rt2x00_dev`.

## Control Flow
TX setup writes TXD words with DMA addresses, TXWI length, frame length, burst flags, WIV state, and QSEL. Queue kick updates `TX_CTX_IDX*` and starts a TX status timer for data queues. Interrupt handling reads and acknowledges `INT_SOURCE_CSR`, masks scheduled interrupt sources, fetches TX statuses immediately from `TX_STA_FIFO`, and schedules tasklets for TX status, TBTT, pre-TBTT, RX done, and autowake. Tasklets call common helpers such as `rt2800_txdone()`, `rt2x00lib_beacondone()`, `rt2x00lib_pretbtt()`, and `rt2x00mmio_rxdone()`, then re-enable their interrupt sources if the radio is still enabled.

## Dependencies
This file depends on `rt2x00mmio` for raw register access and MMIO queue management, `rt2800.h` register fields, `rt2800lib.h` common TX/RX/status helpers, and `rt2800mmio.h` descriptor field definitions. It also uses kernel tasklets, spinlocks, hrtimers, workqueues, kfifo, and MMIO DMA descriptors.

## Integration Points
PCI and SoC drivers install these functions in their `rt2x00lib_ops` and `rt2800_ops` tables. Common rt2x00 lifecycle code calls queue handlers and state transitions through those tables. The TX status timer is installed by `rt2800mmio_probe_hw()` after common RT2800 probing and replaces the generic TX done work handler.

## Risks
Interrupt masking and re-enabling are concurrency-sensitive; missing a re-enable can stall RX/TX/TBTT, while racing masks can cause repeated tasklet scheduling. TX status FIFO overflow or delayed status reads can force no-status completions. Descriptor ownership bits must match hardware semantics or queues can hang. Beacon interval skew correction is AP-specific and hardware-specific, so accidental changes can affect powersave clients.

## Test/Build Signals
Build signals are successful export and linkage into `rt2800pci` and `rt2800soc`. Runtime signals include interrupts being handled without storms, TX completions draining from `TX_STA_FIFO`, RX frames being recycled through `RX_CRX_IDX`, beacon tasklets firing in AP mode, queue flushes completing, and suspend/remove killing tasklets and timers cleanly.
