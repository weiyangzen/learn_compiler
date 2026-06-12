# Research: sources/linux/drivers/mmc/host/cb710-mmc.c

## Purpose

`cb710-mmc.c` implements the MMC/SD function of the ENE CB710 memory card reader. It is a platform driver bound to a slot provided by the CB710 core, uses CB710 port access helpers, performs command and data transfers synchronously with polling and PIO scatterlist iteration, handles card-change interrupts, manages clock/power/bus width setup, and completes MMC requests from bottom-half work.

## Important APIs and Data Structures

- `struct cb710_mmc_reader` from `cb710-mmc.h` stores finish work, the active request, IRQ lock, and last power mode.
- `cb710_clock_divider_log2[]` and `cb710_src_freq_mhz[]` convert PCI configuration clock source information into controller divider programming.
- `cb710_mmc_host` supplies MMC host ops: `.request`, `.set_ios`, `.get_ro`, and `.get_cd`.
- Command/data helpers include `cb710_encode_cmd_flags()`, `cb710_mmc_command()`, `cb710_receive_response()`, `cb710_mmc_transfer_data()`, `cb710_mmc_receive()`, and `cb710_mmc_send()`.
- IRQ enable state is protected only by `reader->irq_lock`, as documented in `cb710_mmc_enable_irq()`.
- PIO data moves through CB710-specific SG dword iterator helpers: `cb710_sg_dwiter_write_from_io()` and `cb710_sg_dwiter_read_to_io()`.

## Control Flow

Probe allocates the MMC host, stores it as platform drvdata, reads the PCI clock source, sets frequency/OCR/capability limits, initializes finish work and IRQ lock, disables MMC interrupts, registers the CB710 slot IRQ callback, calls `mmc_add_host()`, and enables card-insertion status interrupts.

`cb710_mmc_request()` stores the active request, enables test IRQ bits, calls `cb710_mmc_command()` for the main command, optionally issues the stop command, and queues finish work. `cb710_mmc_command()` validates transfer size, programs block count/size, waits for busy bits, writes command flags and argument, resets events, triggers command start, waits for command-sent status, reads and validates response, and then transfers data if present. Data transfer is pure PIO: reads use a FIFO pre-read workaround and configurable read PIO chunk size; writes feed 16-byte chunks while waiting for FIFO empty events. Completion work clears `reader->mrq` and calls `mmc_request_done()`.

Card-change interrupts are handled by the CB710 core callback. The handler acknowledges `CARD_CHANGED`, calls `mmc_detect_change()` when insertion-status IRQs are enabled, and disables test IRQs for unknown interrupts.

## Dependencies

- CB710 core APIs and types from `linux/cb710.h`, including slots, chips, port access, PCI config update, register dump, IRQ handler registration, and SG dword iterators.
- Linux MMC core, PCI config access, platform driver APIs, workqueue, spinlock, delay, and module support.
- Register layout and reader private structure from `cb710-mmc.h`.

## Integration Points

- Platform driver name and alias are `cb710-mmc`.
- The CB710 core owns PCI discovery and slot creation; this driver retrieves `struct cb710_slot` from the platform device.
- `cb710_set_irq_handler()` integrates card-change handling into the parent chip IRQ dispatch.
- `cb710_mmc_select_clock_divider()` reads PCI config register `0x48` and updates config register `0x40`, so clocking crosses from the slot function into PCI-level configuration.
- Suspend/resume disable all MMC IRQs; power and bus configuration are reestablished through later MMC `set_ios()` calls.

## Risks

- Several comments describe guessed or "magic" hardware behavior, including register layout, power-up sequencing, FIFO underflow handling, and the FIFO-read hack.
- Transfers are synchronous polling with fixed loop counts rather than command-specific timeouts; `mmc->max_busy_timeout` is set to match the approximate 2 s wait.
- Non-16-byte block handling is restricted and partly unknown; unsupported transfer shapes return `-EINVAL`.
- `cb710_mmc_request()` queues completion work even after synchronous command handling, so request lifetime depends on no concurrent request entering before finish work clears `reader->mrq`.
- Unknown interrupts disable test IRQ bits, which may hide status sources if the mask assumptions are wrong.

## Test and Build Signals

- Build requires the CB710 core headers and helpers.
- Probe debug output includes source frequency and MMC hostname; `CONFIG_CB710_DEBUG` adds register dumps and wait-loop traces.
- Tests should cover card-detect IRQs, get_ro/get_cd status, clock divider selection with source index zero and nonzero, power-up retry, 1-bit/4-bit bus switching, simple commands, 136-bit responses, single 8-byte reads, normal 16-byte-aligned reads/writes, stop commands, suspend/resume IRQ disabling, and timeout/error event handling.
- Static checks should inspect polling loops, completion work ordering, response opcode validation, and PIO SG iterator bounds.
