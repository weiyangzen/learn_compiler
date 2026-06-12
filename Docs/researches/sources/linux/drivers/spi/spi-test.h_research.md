# Research: sources/linux/drivers/spi/spi-test.h

## Purpose
`spi-test.h` defines the shared data contract for SPI controller tests. It describes how a test case is built from a message template, a bounded transfer array, iteration controls, fill patterns, expected return values, and optional test execution hooks. It is a header-only interface for a test implementation elsewhere.

## Important APIs/Data Structures
The key data structure is `struct spi_test`. It contains a textual description, a `struct spi_message` template, up to `SPI_TEST_MAX_TRANSFERS` `struct spi_transfer` objects, a transfer count, optional `run_test` and `execute_msg` callbacks, an expected return code, iteration length and alignment controls, a transfer mask for applying iterations, fill mode and fill pattern fields, and elapsed time storage.

Constants define limits: four transfers, maximum buffer size of `32 * PAGE_SIZE`, and up to 32 iteration values. `RX(off)` and `TX(off)` encode dummy buffer addresses using high-bit sentinels for later translation. Fill constants cover memset-style patterns, counters of several widths, transfer-byte patterns, and transfer-number fills. `ITERATE_LEN`, `ITERATE_MAX_LEN`, and `ITERATE_ALIGN` provide common test sweeps for transfer length and alignment.

## Control Flow
This header has no executable control flow, but its callback fields define the expected test harness flow. A caller constructs one or more `spi_test` entries, optionally iterates transfer lengths and buffer alignments, fills TX buffers according to `fill_option`, executes `run_test` or the default `spi_test_run_test()`, and ultimately submits SPI messages through `execute_msg` or `spi_test_execute_msg()`. `spi_test_run_tests()` is declared as the batch entry point.

## Dependencies
The header depends on `linux/spi/spi.h` and assumes kernel definitions such as `PAGE_SIZE`, `BIT()`, `u32`, `struct spi_device`, `struct spi_message`, and `struct spi_transfer` are visible through included kernel headers.

## Integration Points
Consumers include this header to define reusable SPI test vectors and call the declared default runner/executor APIs. The dummy `RX()` and `TX()` pointer encodings are an integration contract with the implementation that translates them into real test buffers. The iteration macros provide shared length sets for broad controller coverage.

## Risks
Because dummy buffer addresses are encoded as pointer values, any implementation must translate them before submission to SPI core. `SPI_TEST_MAX_SIZE_HALF` is a sentinel value rather than an actual allocated size. The fill constants are numeric macros inside the struct definition, so consumers must keep values stable. The comments mention `spi_master.dma_alignment`, while modern SPI naming often uses controller terminology; that is a documentation compatibility signal rather than a code issue in this header.

## Test/Build Signals
Build signals are successful inclusion from test code without missing kernel macros or prototype mismatches. Runtime signals depend on the implementation: iteration over zero, boundary, page, 64 KiB, and max-size lengths; TX/RX alignment sweeps; detection of unwritten and do-not-write RX patterns; correct handling of expected error returns; and elapsed time collection for submitted SPI messages.
