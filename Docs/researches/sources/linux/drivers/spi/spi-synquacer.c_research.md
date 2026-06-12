# Research: sources/linux/drivers/spi/spi-synquacer.c

## Purpose
`spi-synquacer.c` implements the Socionext SynQuacer HSSPI controller. It is an interrupt-driven FIFO SPI host with OF and ACPI matching, support for 8/16/24/32-bit words, single/dual/quad transfer widths, and optional controller properties for ACES, RTM, and clock-source selection.

## Important APIs/Data Structures
`struct synquacer_spi` stores device, transfer completion, cached CS/mode/speed/bits-per-word, ACES/RTM flags, active buffers, clock source, MMIO registers, remaining TX/RX words, bus width, transfer direction, and IRQ names. `read_fifo()` and `write_fifo()` select 8-, 16-, or 32-bit repeated IO access based on configured bits per word; 24-bit words are handled with 32-bit FIFO access.

Main SPI callbacks are `synquacer_spi_set_cs()` and `synquacer_spi_transfer_one()`. Configuration is concentrated in `synquacer_spi_config()`, and module initialization/reset sequencing is in `synquacer_spi_enable()`.

## Control Flow
Probe allocates a SPI host, maps registers, determines clock source from ACPI property or OF `"clock-names"`, enables the chosen clock, derives max/min speed, reads ACES/RTM booleans, requests separate RX and TX IRQs, sets mode and word-size masks, enables the hardware, enables runtime PM, and registers the controller.

`synquacer_spi_transfer_one()` stops old transfer state, flushes FIFOs, temporarily promotes eligible 8-bit aligned transfers to 32-bit words for FIFO efficiency, calls `synquacer_spi_config()`, initializes word counters, primes TX FIFO if needed, sets RX thresholds if needed, clears interrupts, starts the data mover, enables either TX-empty or RX-threshold interrupts, and waits for completion. RX transfers explicitly stop the data mover and drain leftover FIFO data into a local scratch buffer after completion.

The RX IRQ drains FIFO when threshold or slave-release bits fire and completes when `rx_words` reaches zero. The TX IRQ writes more FIFO data until `tx_words` reaches zero, then disables TX interrupts and completes.

## Dependencies
The driver depends on SPI core, platform resources, OF/ACPI matching, clocks, runtime PM, completions, IRQs, MMIO, and device properties. It does not use DMAengine; the hardware data mover is controlled through HSSPI DM registers but data movement to/from memory is CPU FIFO access.

## Integration Points
It registers platform driver `synquacer-spi` with compatible `socionext,synquacer-spi` and ACPI ID `SCX0004`. The SPI host exposes four chip selects, single/dual/quad TX/RX mode bits, 8/16/24/32 BPW masks, and `auto_runtime_pm`. Device properties influence clock source, ACES, RTM, and ACPI max speed.

## Risks
The source snapshot contains duplicated condition text around the cached-config check and duplicated `IS_ERR(sspi->regs)` line, which are build/readability risks. Full duplex is rejected for dual/quad widths, so spi-mem style command/address/data sequences must use compatible single-direction phases. FIFO width promotion mutates `xfer->bits_per_word` temporarily; the restore path is present but future error handling must preserve it. RX cleanup drains into a stack scratch buffer, relying on bounded FIFO depth. Clock source discovery is strict for OF and may fail if clock names differ.

## Test/Build Signals
Build signals include OF and ACPI table compilation and the repeated-line anomalies. Runtime tests should cover probe via OF and ACPI, 8/16/24/32-bit transfers, 8-bit transfers promoted to 32-bit access, dual and quad half-duplex transfers, timeout on missing IRQs, suspend/resume re-enabling the module, and CS selection/stop behavior across multi-transfer messages.
