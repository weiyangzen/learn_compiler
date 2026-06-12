# Research: sources/linux/include/trace/events/spi-mem.h

## Purpose
This header defines tracepoints for SPI memory operations. It records the beginning and end of SPI-mem transactions, including command/address/dummy phases, bus widths, DTR flags, max frequency, and sampled TX/RX data.

## Important APIs/data structures
Generated APIs are `trace_spi_mem_start_op()` and `trace_spi_mem_stop_op()`. `decode_dtr()` prints single-transfer-rate or double-transfer-rate markers. `spi_mem_start_op` records memory device name, serialized opcode/address/dummy bytes, optional outgoing data capped at 64 bytes, total data length, max frequency, bus widths, and DTR booleans. `spi_mem_stop_op` records memory device name, total data length, and optional incoming data capped at 64 bytes.

## Control flow
SPI-mem core or controller code emits the start trace before executing a memory operation and the stop trace after completion. The start event serializes the opcode, big-endian address bytes, and dummy bytes into one dynamic array, and copies TX data only for `SPI_MEM_DATA_OUT`. The stop event copies RX data only for `SPI_MEM_DATA_IN`.

## Dependencies
The header includes `<linux/tracepoint.h>` and `<linux/spi/spi-mem.h>`. It depends on `struct spi_mem`, `struct spi_mem_op`, `SPI_MEM_DATA_OUT`, `SPI_MEM_DATA_IN`, and the `min()` helper.

## Integration points
These events integrate with SPI memory devices such as flashes, SPI controller drivers, tracingfs, perf, and BPF. They help diagnose incorrect opcodes, address widths, dummy cycles, bus-width/DTR negotiation, frequency selection, and data-phase behavior.

## Risks
The trace copies up to 64 bytes of payload, which can expose flash/register contents and add overhead. Address serialization must stay aligned with `spi_mem_op` semantics. Operations without data or with dummy buffers produce empty dynamic arrays, which consumers must handle.

## Test/build signals
Build signals include correct use of `TRACE_SYSTEM_VAR spi_mem` and generated trace definitions. Runtime signals include start/stop pairs around SPI-mem operations, readable command/address/dummy bytes, and TX or RX data samples matching operation direction.
