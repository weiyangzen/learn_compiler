# Research: sources/linux/drivers/soundwire/cadence_master.c

## Purpose
This file implements the shared Cadence SoundWire Master helper used by platform-specific master drivers. It covers register access, command transfer, interrupt handling, reset/init, PDI and stream setup, clock-stop/restart, debugfs hooks, and Cadence-specific BPT/BRA DMA buffer formatting and response validation.

## Important APIs and Data Structures
- `struct sdw_cdns` is the Cadence context declared in `cadence_master.h`.
- Exported lifecycle/config APIs include `sdw_cdns_probe()`, `sdw_cdns_soft_reset()`, `sdw_cdns_init()`, `sdw_cdns_exit_reset()`, `sdw_cdns_enable_interrupt()`, `sdw_cdns_pdi_init()`, and `cdns_bus_conf()`.
- Transfer APIs are `cdns_xfer_msg()`, `cdns_xfer_msg_defer()`, and `cdns_read_ping_status()`.
- PM helpers are `sdw_cdns_is_clock_stop()`, `sdw_cdns_clock_stop()`, and `sdw_cdns_clock_restart()`.
- Stream/PDI helpers are `cdns_set_sdw_stream()`, `sdw_cdns_alloc_pdi()`, and `sdw_cdns_config_stream()`.
- BPT/BRA helpers compute bandwidth and buffer sizes, prepare write/read DMA buffers, and validate write/read responses.

## Control Flow
Initialization sets up clock dividers and frame shape from bus properties, flushes command FIFOs, enables command-accept mode, disables wake blocking, and configures MCP operation mode. Reset helpers assert self-clearing hardware bits and commit changes through `MCP_CONFIG_UPDATE`.

Ordinary transfers optionally program SCP address pages, split messages into Cadence FIFO-sized chunks, write command words, wait for RX watermark completion, read response FIFO entries in the IRQ handler, and interpret ACK/NACK/no-ACK. Deferred transfers support only single-message commands and complete through `bus->defer_msg`.

The hard IRQ handler validates the interrupt source, handles RX watermark completions, logs parity and bus clash errors, clears data-port test interrupts, masks slave-status interrupts, and schedules worker processing. The worker reads and clears slave status registers, combines them into a 64-bit status bitmap, calls `sdw_handle_slave_status()`, loops for device-0 enumeration races, and unmasks slave interrupts.

Port operations program banked Cadence DPN configuration, channel enable, sample control, offset, and h-control registers. Debugfs-only loopback settings can copy source port configuration into a target port.

Clock stop masks slave interrupts, optionally blocks wake, commits config, prepares slaves through bus-core clock-stop APIs, broadcasts clock stop, and waits for the clock-stop status bit. Restart clears clock stop, re-enables command accept, optionally restores normal operation without bus reset, and calls `sdw_bus_exit_clk_stop()`.

BPT/BRA helpers calculate usable payload per frame after protocol overhead, build interleaved Cadence DMA buffers with CRC8 and frame counters, add fake read frames when requested, and validate response headers, footers, counters, ACK status, data CRC, and section boundaries.

## Dependencies
The file depends on the SoundWire bus core, Cadence context definitions, Linux completions/workqueues/interrupts/debugfs/runtime PM, CRC8, ASoC DAI types, and register definitions from SoundWire public headers.

## Integration Points
- Platform drivers allocate and fill `struct sdw_cdns`, call `sdw_cdns_probe()`, set `bus.ops`, register IRQs, and call init/reset helpers.
- SoundWire core invokes `cdns_xfer_msg()` and port ops through the master bus callbacks.
- Master interrupt lines call `sdw_cdns_irq()` and may use the exported threaded handler where integrated.
- Intel-specific code commonly consumes the Cadence PDI and stream helpers.
- Debugfs exposes Cadence registers, hardware reset, parity-error injection, and PDI loopback controls.

## Risks
- Debugfs parity injection and hardware reset intentionally taint the kernel and can alter hardware state behind normal driver sequencing.
- BPT/BRA buffer functions cast DMA buffers to `u32 *`; callers must provide suitably aligned buffers and correct sizes.
- Deferred transfer returns `-ENOTSUPP` from a function typed as `enum sdw_command_response`, which relies on higher-level handling not treating it as a normal enum value.
- Interrupt masking/unmasking must be coordinated with suspend paths to avoid lost slave status updates.
- Clock-stop paths distinguish between real errors and `-ENODATA` from absent slaves; platform code must interpret this carefully.

## Test and Build Signals
- Build requires `CONFIG_SOUNDWIRE_CADENCE` and `CRC8`.
- Transfer tests should cover FIFO chunking, paged accesses, timeout, NACK, ignored, and deferred single-command paths.
- IRQ tests should simulate RX watermark, parity, clash, DP test, and slave attach/alert/detach events.
- PM tests should cover clock stop/restart with and without bus reset and with wake blocking.
- BPT tests should verify buffer-size calculations, CRC generation, frame counters, odd-length payload padding, read remainders, fake frames, and response validation failures.
