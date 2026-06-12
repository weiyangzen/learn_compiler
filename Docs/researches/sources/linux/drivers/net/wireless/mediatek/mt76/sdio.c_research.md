# Research: sources/linux/drivers/net/wireless/mediatek/mt76/sdio.c

## Purpose
This file supplies the shared SDIO bus implementation for mt76 Connac-class devices. It covers register access, host ownership, SDIO interrupt setup, queue allocation, worker setup, TX status processing, and bus deinitialization.

## Important APIs/Data Structures
Exports include `mt76s_rr`, `mt76s_wr`, `mt76s_rmw`, `mt76s_write_copy`, `mt76s_read_copy`, `mt76s_wr_rp`, `mt76s_rd_rp`, `mt76s_hw_init`, `mt76s_alloc_rx_queue`, `mt76s_alloc_tx`, `mt76s_init`, and `mt76s_deinit`. It uses `struct mt76_sdio`, `struct mt76_queue`, SDIO mailbox registers, and `struct mt76_worker`.

## Control Flow
Before MCU startup, register reads/writes go through SDIO mailbox handshakes; once MCU is running, the file delegates to MCU bus operations. `mt76s_hw_init` enables the SDIO function, claims driver ownership, sets block size, configures interrupt bits and RX aggregation, then claims the SDIO IRQ. `mt76s_init` installs queue ops and workers. RX and TX completion are separated into net/status/stat workers that drain software queues and call driver callbacks.

## Dependencies
Dependencies include Linux MMC/SDIO APIs, `sdio.h` register definitions, mt76 worker helpers, queue ops, and driver callbacks such as `tx_prepare_skb`, `rx_skb`, and `tx_status_data`.

## Integration Points
This file is the bus glue used by SDIO mt76 device drivers. It provides `dev->bus`, `dev->queue_ops`, host function state, and worker-driven TX/RX completion.

## Risks
Host claiming, mailbox polling, queue accounting, and worker teardown must line up with device removal and suspend. Errors can leave SDIO ownership, IRQs, or SKBs stranded. `mt76s_tx_queue_skb` stores the original length before driver preparation, so callers rely on consistent buffer sizing.

## Test/Build Signals
Signals include successful SDIO probe, driver-owned WHLPCR state, claimed IRQ, allocated TX/RX queues, TX completion wakeups, and no timeout logs from mailbox or ownership polling.
