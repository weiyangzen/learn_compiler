# Research: sources/linux/include/trace/events/spi.h

## Purpose
This header defines SPI core tracepoints for controller busy/idle state, device setup, chip-select toggles, message lifecycle, and transfer payload snapshots.

## Important APIs/data structures
Generated APIs include `trace_spi_controller_idle`, `trace_spi_controller_busy`, `trace_spi_setup`, `trace_spi_set_cs`, `trace_spi_message_submit`, `trace_spi_message_start`, `trace_spi_message_done`, `trace_spi_transfer_start`, and `trace_spi_transfer_stop`. Event classes model `struct spi_controller`, `struct spi_message`, and `struct spi_transfer`.

Important fields include bus number, chip select, mode flags, bits per word, maximum speed, setup status, chip-select enable state, message pointer, frame length, actual length, transfer pointer, transfer length, and up to 64 bytes of TX/RX buffers. Helper macros skip controller dummy TX/RX buffers.

## Control flow
SPI core/controller code emits controller state transitions, setup results, chip-select changes, message submission/start/done, and transfer start/stop. Transfer tracepoints copy bounded TX/RX snapshots only when the buffers are non-null and not controller dummy buffers.

## Dependencies
The header includes `<linux/ktime.h>` and `<linux/tracepoint.h>` and relies on SPI core types and helpers such as `spi_get_chipselect()`, mode flags, dummy buffers, and message/transfer fields being visible to callers.

## Integration points
The events integrate with SPI controller drivers, SPI client debugging, ftrace/perf/BPF, and protocol analysis. They allow bus/chip-select-level tracing of setup, message queueing, transfer lengths, and sample bytes.

## Risks
Payload snapshots can expose device data and create overhead on busy buses. The 64-byte cap means traces are diagnostic samples, not full transfer captures. The header's closing comment references `_TRACE_POWER_H`, which is misleading but harmless unless copied into tooling assumptions.

## Test/build signals
Build signals include generated `spi:*` events and valid dynamic arrays for transfer buffers. Runtime signals include submit/start/done ordering per message, actual length matching completed transfers, chip-select events bracketing transfers, and correct suppression of dummy buffers.
