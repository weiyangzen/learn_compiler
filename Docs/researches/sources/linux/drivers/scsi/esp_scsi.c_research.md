# Research: sources/linux/drivers/scsi/esp_scsi.c

## Purpose

`esp_scsi.c` is the generic Linux SCSI core for NCR/Emulex ESP-family SCSI chips and compatible variants. It provides command queueing, DMA/PIO command submission, target negotiation, disconnect/reconnect handling, SCSI phase event processing, interrupt handling, reset/error recovery, SPI transport integration, and exported registration helpers for platform-specific front-end drivers.

## Important APIs and Data Structures

Exported APIs are `scsi_esp_cmd`, `scsi_esp_intr`, `scsi_esp_register`, `scsi_esp_unregister`, `scsi_esp_template`, and optionally `esp_send_pio_cmd` when `CONFIG_SCSI_ESP_PIO` is enabled.

The central structures come from `esp_scsi.h`: `struct esp`, `struct esp_driver_ops`, `struct esp_cmd_entry`, `struct esp_cmd_priv`, `struct esp_target_data`, and `struct esp_lun_data`. The file also defines module parameters `esp_bus_reset_settle` and `esp_debug`, debug bit masks, chip name strings, and a SPI transport template.

Important internal functions include `esp_reset_esp`, DMA mapping/pointer helpers, tag allocation/freeing, autosense setup, `esp_maybe_execute_command`, `esp_finish_select`, `esp_reconnect`, message-in negotiation handlers, `esp_process_event`, `__esp_interrupt`, SCSI EH callbacks, and SPI transport setters for offset/period/width.

## Control Flow

A front-end allocates a SCSI host using `scsi_esp_template`, fills `struct esp` fields and operations, registers an IRQ handler using `scsi_esp_intr`, then calls `scsi_esp_register`. Registration sets host limits, computes clock parameters, detects chip revision, initializes software queues and target negotiation state, resets the DMA engine and chip, waits for bus-reset settle time, adds the SCSI host, and scans the bus.

SCSI commands enter `esp_queuecommand`. The driver allocates or reuses an `esp_cmd_entry`, attaches the `scsi_cmnd`, queues it, and calls `esp_maybe_execute_command`. If the bus is free, that function selects an issuable command, allocates a LUN tag, maps DMA, saves data pointers, prepares identify/tag/negotiation messages, writes target sync/config registers, and starts selection with either direct select, select with ATN, select-and-stop, or tagged select.

Interrupt handling runs under the host lock. `scsi_esp_intr` checks the front-end `irq_pending` operation and loops over quick follow-up interrupts. `__esp_interrupt` snapshots ESP status/step/interrupt registers, handles reset/gross/spurious errors, reads HME FIFO when needed, routes reselection through reconnect logic, finishes selection when appropriate, and drives the software event machine until the interrupt is consumed.

`esp_process_event` is the SCSI phase engine. It transitions through command, data in/out, data done, status, message in/out, free-bus, check-phase, and reset events. It starts DMA transfers with length limits, drains/invalidates DMA, advances data pointers, processes status and autosense, handles disconnects, and schedules resets on unexpected phases or messages.

## Dependencies

This file depends on Linux module, delay, completion, list, IRQ, DMA, SCSI mid-layer, SCSI tagging, SCSI debug, and SPI transport APIs. Hardware-specific dependencies are abstracted through `struct esp_driver_ops`: register read/write, IRQ pending, DMA length limit, DMA reset/drain/invalidate, DMA command submission, and DMA error reporting.

It includes `esp_scsi.h` for register definitions, command/status/event constants, chip revisions, state structures, and exported declarations.

## Integration Points

Platform front-end drivers integrate by using `scsi_esp_template`, filling `struct esp`, implementing `esp_driver_ops`, mapping registers and command DMA buffers, installing `scsi_esp_intr`, and calling `scsi_esp_register`/`scsi_esp_unregister`.

SCSI mid-layer integration is through the host template: queuecommand, target allocation/destruction, device init/configure/destroy, abort, bus reset, host reset, queue depth, S/G limits, and private command size.

SPI transport integration exposes and negotiates sync offset, period, width, and signalling. Domain validation is triggered during device configuration through SPI transport helpers.

## Risks

The event machine is tightly coupled to hardware interrupt bits and SCSI phase transitions. Unexpected phase, stale FIFO state, or DMA direction mistakes can force bus reset and complete all active commands with `DID_RESET`.

Disconnected tagged commands require correct per-LUN tag tracking and reselection message parsing. The abort handler explicitly cannot abort disconnected commands and relies on higher-level SCSI EH to escalate.

Clock conversion and chip revision detection directly influence sync timing and register programming. Incorrect `cfreq`, `cfact`, or revision classification can cause selection timeouts or negotiation failures.

DMA pointer accounting is split between SCSI scatterlists, private saved pointers, autosense buffers, and front-end length limits. Residual or segment-boundary errors can corrupt data progress and trigger resets.

The optional PIO path casts DMA addresses to CPU pointers for programmed I/O style transfer helpers, so it is only appropriate for front-ends that intentionally wire `send_dma_cmd` to this mode.

## Test and Build Signals

Build signals include exported symbol resolution for front-end drivers, valid SCSI host template fields, successful SPI transport attach/release, and optional `CONFIG_SCSI_ESP_PIO` compilation.

Runtime validation should cover registration/unregistration from a front-end, chip revision logging, initial bus reset and scan, command queueing, tagged and untagged commands, sync/wide negotiation, data in/out transfers across S/G boundaries, autosense after check condition, disconnect/reconnect, queue-full reporting, abort of queued/current commands, bus reset, host reset, DMA error handling, and debug logging controlled by `esp_debug`.
