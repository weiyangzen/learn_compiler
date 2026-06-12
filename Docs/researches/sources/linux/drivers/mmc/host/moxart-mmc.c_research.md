# Research: sources/linux/drivers/mmc/host/moxart-mmc.c

## Purpose

This file implements the MOXA ART/Faraday FTMDC010 MMC host driver as a platform driver. It programs a simple register interface, sends commands synchronously, transfers data using DMA when channels are available and suitable, falls back to interrupt-assisted PIO, and exposes basic MMC host operations for request handling, bus setup, and write-protect status.

## Important APIs/Data Structures

- Register offsets such as `REG_COMMAND`, `REG_ARGUMENT`, `REG_DATA_CONTROL`, `REG_STATUS`, `REG_INTERRUPT_MASK`, `REG_POWER_CONTROL`, and `REG_DATA_WINDOW` define the controller MMIO layout.
- Status and control masks such as `MASK_RSP`, `MASK_DATA`, `FIFO_ORUN`, `FIFO_URUN`, `DCR_DMA_EN`, and `CMD_EN` drive command/data completion and FIFO handling.
- `struct moxart_host` holds MMIO base, physical register address, DMA channels/descriptors, current MMC request, SG cursor, completions for DMA/PIO, FIFO width, clock-derived rate, timeout, and removal state.
- `moxart_ops` implements `.request`, `.set_ios`, and `.get_ro`.
- `moxart_mmc_driver` binds compatible strings `moxa,moxart-mmc` and `faraday,ftsdc010`.

## Control Flow

- Probe allocates the MMC host, reads MMIO and IRQ resources from DT, gets the clock, maps registers, parses MMC DT properties, requests DMA channels if available, configures DMA slave addresses, derives host limits, resets the controller, requests the IRQ, and registers the host.
- `moxart_request()` initializes completions, records `host->mrq`, checks card-detect status, prepares data registers if needed, sends the command, then performs DMA or waits for PIO completion before polling final data status and optional stop command.
- `moxart_send_command()` clears response status, writes the argument, builds the command word from opcode and response flags, starts the command, polls `MASK_RSP`, records timeout/CRC errors, and reads short or long responses.
- `moxart_prepare_data()` computes transfer length, validates power-of-two block size, initializes the SG cursor, resets FIFO/data state, writes timer and length registers, and sets data direction plus DMA enable when `moxart_use_dma()` permits.
- `moxart_transfer_dma()` maps the SG list, prepares a DMAengine slave descriptor in the correct direction, waits for DMA completion, marks all bytes transferred, and unmaps the SG list.
- `moxart_transfer_pio()` services FIFO underrun/overrun status, pushes or pulls 32-bit words through `REG_DATA_WINDOW`, advances SG segments, and completes when the requested data length has been transferred.
- `moxart_irq()` handles card-change removal and FIFO PIO events. `moxart_set_ios()` programs the clock divider, power register, and bus width.

## Dependencies

- Kernel subsystems: platform bus, Device Tree address/IRQ parsing, MMC core, DMAengine, clocks, MMIO, interrupts, completions, spinlocks, and scatterlists.
- Uses generic MMC helpers such as `mmc_of_parse()`, `mmc_request_done()`, and `mmc_dev()`.
- DMA use depends on named `tx` and `rx` channels; absence falls back to PIO unless probe defers.

## Integration Points

- The MMC core invokes `moxart_request()` for all commands and data transfers and `moxart_set_ios()` for power, clock, and bus-width changes.
- DMAengine integration is optional and configured at probe with register-window addresses for `REG_DATA_WINDOW`.
- Card-change interrupts feed `mmc_detect_change()` and terminate outstanding DMA if a card is removed mid-transfer.
- DT integration supplies the compatible string, register resource, IRQ, clock, optional DMA channels, and generic MMC host properties.

## Risks

- Commands are polled while the host spinlock is held, and data transfer can temporarily drop and reacquire the lock. Changes must avoid deadlocks and request races.
- `BUG_ON()` in data preparation assumes the MMC core will provide power-of-two block sizes; invalid data can crash the kernel.
- DMA completion timeout is not strongly checked before marking all bytes transferred, so DMA error/timeout handling is relatively weak.
- PIO uses `sg_virt()` and 32-bit FIFO accesses, making unaligned or highmem SG entries risky if the MMC core ever supplies them.
- Card-detect polarity appears tied to hardware status bits; misinterpreting `CARD_DETECT` can reject present cards.

## Test/Build Signals

- Build coverage requires the Moxart MMC platform driver and DMAengine headers.
- Probe logs and successful `mmc_add_host()` confirm register, IRQ, clock, and optional DMA resources.
- Runtime tests should include command-only transactions, single and multi-block reads/writes, DMA-enabled and PIO-only operation, card removal during transfer, write-protect reads, and bus-width/clock changes.
- Error testing should cover response timeout, response CRC failure, data timeout, data CRC failure, and DMA channel absence or probe deferral.
