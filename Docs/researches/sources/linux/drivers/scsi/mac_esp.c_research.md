# Research: sources/linux/drivers/scsi/mac_esp.c

## Purpose
`mac_esp.c` is the Macintosh Quadra front-end for the generic ESP SCSI core. It maps classic Mac ESP register addresses, implements pseudo-DMA or PIO transfer hooks, handles shared edge-triggered SCSI IRQ delivery for up to two ESP devices, and registers ESP hosts as platform devices.

## Important APIs/Data Structures
`struct mac_esp_priv` stores the generic `struct esp` pointer plus optional pseudo-DMA status and I/O register addresses. A global `esp_chips[2]` array and `esp_chips_lock` coordinate shared IRQ handling for two possible controllers.

`mac_esp_ops` implements `struct esp_driver_ops`: byte register read/write, IRQ-pending detection, DMA length limit, no-op DMA reset/drain/invalidate hooks, pseudo-DMA command submission, and DMA error reporting. The PDMA transfer engine is `mac_esp_send_pdma_cmd()`, backed by `mac_esp_wait_for_dreq()`, `mac_esp_wait_for_empty_fifo()`, and the `MAC_ESP_PDMA_LOOP` m68k assembly copy loop.

The platform driver uses `esp_mac_probe()` and `esp_mac_remove()`, with module metadata and alias `"platform:mac_esp"`.

## Control Flow
Probe first verifies the machine is a Macintosh and the platform ID is 0 or 1. It allocates a SCSI host with `scsi_esp_template`, initializes `struct esp`, allocates a command block, creates private state, selects register/clock/PDMA addresses based on `macintosh_config->scsi_type`, and chooses either PDMA or PIO. Quadra and Quadra2 use PDMA; Quadra3 forces PIO because the PSC DMA controller is not driven here.

The first probed controller requests `IRQ_MAC_SCSI`; the second probe may see `request_irq()` fail but can still attach if the other ESP chip is already registered, because the shared ISR scans both chips. `mac_scsi_esp_intr()` repeatedly checks both controller status registers for `ESP_STAT_INTR` and calls `scsi_esp_intr()` until no chip reports an interrupt, avoiding missed transitions on edge-triggered shared IRQs.

For PDMA, `mac_esp_send_pdma_cmd()` programs ESP transfer counters, issues the ESP command, waits for DREQ, copies data with the assembly loop, and for reads waits for FIFO drain and recomputes the remaining count from ESP counters. Timeouts or unexpected interrupts set `esp->send_cmd_error`.

Removal unregisters the ESP core, removes the chip from the shared IRQ array, frees the IRQ only when no chip remains, frees private/command-block memory, and drops the SCSI host.

## Dependencies
The file depends on m68k Macintosh platform globals (`MACH_IS_MAC`, `macintosh_config`), Nubus I/O accessors, VIA2 SCSI DRQ helpers, Mac IRQ constants, DMA/scatterlist headers, and the generic ESP SCSI core through `esp_scsi.h`.

## Integration Points
The driver delegates SCSI protocol handling to `scsi_esp_register()`, `scsi_esp_unregister()`, `scsi_esp_intr()`, and `esp_send_pio_cmd()`. It provides platform-specific register and transfer operations through `esp_driver_ops` and binds through the platform driver named `mac_esp`.

## Risks
The global `mac_esp_ops` is mutated to use `esp_send_pio_cmd` when one probed controller lacks PDMA, which can affect later controllers because the ops structure is shared. PDMA loops are architecture-specific inline assembly with exception-table recovery and must match m68k bus-error behavior. The shared IRQ logic relies on correctly maintaining `esp_chips[]`; stale entries would route interrupts to freed hosts.

## Test/Build Signals
Build coverage requires m68k Mac and ESP core support. Runtime signals include correct PDMA/PIO selection messages, successful registration for one or two controllers, stable shared IRQ handling with no missed interrupts, PDMA timeout/error reporting through `send_cmd_error`, and clean IRQ release only after the final ESP chip is removed.
