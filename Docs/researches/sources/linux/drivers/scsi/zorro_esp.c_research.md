# Research: sources/linux/drivers/scsi/zorro_esp.c

## Purpose
Implements an Amiga Zorro frontend for NCR5C9x ESP SCSI controllers across several Phase5 and Fastlane board variants. It supplies board-specific register, interrupt, and DMA operations to the generic ESP SCSI core.

## Important APIs/Data Structures
Defines board DMA register layouts, `struct zorro_esp_priv`, `struct zorro_driver_data`, multiple `struct esp_driver_ops` instances, `zorro_esp_boards`, and `zorro_esp_zorro_tbl`. Key functions are `zorro_esp_probe`, `zorro_esp_remove`, `zorro_esp_send_*_dma_cmd`, IRQ-pending helpers, and DMA limit/invalidate helpers.

## Control Flow
Probe identifies Zorro II versus Zorro III addressing, fixes the shared Blizzard/Fastlane id when necessary, reserves the device, allocates a SCSI host and ESP state, maps ESP and DMA registers, optionally verifies that a SCSI option is present, allocates the ESP command block, requests the shared Amiga ports IRQ, and registers with `scsi_esp_register`. Command DMA dispatch is delegated through per-board `esp_driver_ops`, with message-in phases falling back to PIO and other phases programming each board's DMA registers before issuing ESP commands.

## Dependencies
Depends on Amiga Zorro APIs, m68k Amiga IRQ and address helpers, DMA mapping/sync, cache behavior, SCSI ESP core (`esp_scsi.h`), SCSI transport SPI, and board-specific register layouts.

## Integration Points
Registers as a Zorro driver using `zorro_register_driver`. Integrates with the ESP core through `scsi_esp_template`, `scsi_esp_intr`, `scsi_esp_register`, and `scsi_esp_unregister`; each supported board is selected through table-driven `esp_driver_ops`.

## Risks
Hardware variants share IDs and require runtime fixups, leaving some Cyberstorm060 ambiguity noted in comments. DMA direction bits differ by board and are easy to invert. Fastlane Z3 maps a broad board window and writes DMA addresses through board memory. Optional SCSI detection rejects boards without the SCSI chip. Cleanup has many mapped resources and must follow the probe failure labels exactly.

## Test/Build Signals
Build needs Amiga Zorro, m68k hardware headers, SCSI ESP core, SPI transport, DMA mapping, and supported board ids. Runtime coverage should include each board op table, Zorro II and Zorro III mapping paths, PIO fallback for message phases, DMA read/write commands, IRQ filtering, failed SCSI-option detection, and remove/failure unwinding.
