# Research: sources/linux/drivers/media/pci/ttpci/budget-core.c

## Purpose
`budget-core.c` is the shared base layer for SAA7146-based "budget" DVB PCI cards. It owns DMA transport-stream capture setup, DVB demux registration, I2C adapter creation, common frontend-status hooks, DEBI bus helpers, and the interrupt bottom half that pushes MPEG-TS packets into the DVB software demux.

## Important APIs/data structures
The central object is `struct budget` from `budget.h`, with DMA state (`grabbing`, `pt`, `buffer_*`, `ttbp`), DVB state (`dvb_adapter`, `demux`, `dmxdev`, `dvb_net`), frontend state (`dvb_frontend`, `read_fe_status`, `fe_synced`), and locks (`feedlock`, `debilock`). Exported entry points are `ttpci_budget_init()`, `ttpci_budget_deinit()`, `ttpci_budget_init_hooks()`, `ttpci_budget_irq10_handler()`, `ttpci_budget_set_video_port()`, `ttpci_budget_debiread()`, and `ttpci_budget_debiwrite()`. Module parameters are `debug` and `bufsize`.

## Control flow
Initialization sizes the TS DMA buffer according to card type, registers a DVB adapter, prepares SAA7146 stream and GPIO state, registers the I2C adapter, parses EEPROM MAC data, allocates a vmalloc DMA buffer/page table, initializes bottom-half work, powers the frontend, and calls `budget_register()` to publish demux, dmxdev, hardware/memory frontends, and DVB net. Feeding starts through `budget_start_feed()`, which calls `start_ts_capture()` only when the first demux feed arrives and frontend lock is present. Frontend `read_status` is wrapped by `budget_read_fe_status()` so capture starts/stops when `FE_HAS_LOCK` changes. IRQ10 queues `vpeirq()`, which syncs DMA memory, computes the producer pointer, handles ring wraparound, and passes whole 188-byte packets to `dvb_dmx_swfilter_packets()`.

## Dependencies
This file depends on the SAA7146 register/DMA/I2C helpers, Linux DVB demux, dmxdev, dvb_net, workqueue, spinlock, and DMA synchronization APIs. It includes `budget.h` and `ttpci-eeprom.h`; card-specific frontend attachment is intentionally left to users such as `budget.c`.

## Integration points
Card drivers call `ttpci_budget_init()` from their SAA7146 extension attach hook, set `dev->ext_priv` to the allocated `struct budget`, attach/register a frontend, and call `ttpci_budget_init_hooks()` to install the read-status wrapper. Other budget-family modules can use the exported DEBI helpers for external bus access. The SAA7146 extension routes IRQ mask `MASK_10` into `ttpci_budget_irq10_handler()`.

## Risks
The DMA path is sensitive to buffer sizing, packet alignment, SAA7146 register programming, and synchronization between feed state, frontend lock state, and IRQ work. `vpeirq()` assumes the hardware pointer is valid after rounding down to a TS packet boundary. Buffer overruns are only reported through warning counters. The DEBI helpers return zero on invalid byte counts, which can mask misuse. Capture restarts during video-port changes hold `feedlock`, so future changes must preserve lock ordering with the frontend status hook and IRQ work.

## Test/build signals
Build coverage comes from compiling the budget core module with SAA7146 and DVB media support enabled. Runtime signals include successful DVB adapter/demux registration, correct DMA buffer size logs, frontend lock transitions starting capture, steady TS demux data without buffer warnings, and clean module removal after `cancel_work_sync()`.
