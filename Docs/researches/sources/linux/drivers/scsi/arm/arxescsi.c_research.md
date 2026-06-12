# Research: sources/linux/drivers/scsi/arm/arxescsi.c

## Purpose
Implements the ARXE 16-bit SCSI expansion-card driver as a thin board-specific wrapper around the generic FAS216 core, using pseudo-DMA/PIO style data movement rather than a real DMA channel.

## Important APIs/Data Structures
`struct arxescsi_info` embeds `FAS216_Info`, an `expansion_card` pointer, and the mapped base address. The board supplies FAS216 DMA callbacks: `arxescsi_dma_setup()`, `arxescsi_dma_pseudo()`, and `arxescsi_dma_stop()`. `arxescsi_template` uses `fas216_noqueue_command`, FAS216 EH callbacks, `struct fas216_cmd_priv` command private data, and host parameters for an interruptless/polled command model.

## Control Flow
`arxescsi_probe()` requests expansion-card resources, maps the MEMC region, allocates a SCSI host, fills FAS216 I/O configuration (`io_base`, shift, clock, select timeout, async period, no sync depth, no disconnects, pseudo-DMA capability), calls `fas216_init()`, and then `fas216_add()`. Command execution is delegated to `fas216_noqueue_command()`, which polls FAS216 interrupts internally. Data transfer setup always returns `fasdma_pseudo`; `arxescsi_dma_pseudo()` loops while the FAS216 interrupt bit is clear and the board DMA status reports DRQ, then reads/writes 16-bit pseudo-DMA data, using an ARM assembly fast path for 256-byte write blocks.

## Dependencies
Depends on Acorn expansion-card APIs, memory-mapped I/O, SCSI host/EH headers, and the local `fas216.h`. It does not use `arm_scsi.h` directly because the generic FAS216 core owns command cursor initialization.

## Integration Points
Registers an `ecard_driver` for `MANU_ARXE/PROD_ARXE_SCSI`. It integrates with FAS216 through populated `FAS216_Info` fields and board DMA callbacks. Its `.show_info` delegates host, stats, and device reporting to `fas216_print_*()`.

## Risks
The comments state the driver was experimental and based on available hardware assumptions. It uses inline ARM assembly for pseudo-DMA writes and tight polling loops without broad timeout logic. The host template has `can_queue = 0` and uses no IRQ/DMA channel, so command throughput and latency depend on polling. Sync depth and disconnects are disabled, reducing protocol complexity but limiting performance.

## Test/Build Signals
Build requires ARM inline assembly support, expansion-card IDs, and FAS216 symbols. Runtime signals include successful chip detection via `fas216_add()`, stable pseudo-DMA reads/writes under interrupt/DRQ transitions, and successful SCSI scan on ARXE hardware without real DMA or IRQ-backed queueing.
