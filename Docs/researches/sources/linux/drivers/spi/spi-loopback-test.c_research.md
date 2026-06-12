# Research: sources/linux/drivers/spi/spi-loopback-test.c

## Purpose
`spi-loopback-test.c` is an SPI protocol driver and exported test framework for exercising SPI controller behavior with many `spi_message` layouts, buffer alignments, lengths, TX-only/RX-only/full-duplex patterns, optional loopback checking, and timing validation.

## Important APIs/data structures
- Module parameters control simulation, dumps, loopback checking, SPI_LOOP/SPI_NO_CS requests, selected length/test, vmalloc buffers, range checking, delay, and compatible override.
- Static `spi_tests[]` describes built-in test messages with transfer templates and iteration rules.
- Exported helpers are `spi_test_execute_msg()`, `spi_test_run_test()`, and `spi_test_run_tests()`.
- Internal helpers translate pseudo TX/RX offsets into allocated buffers, fill patterns, dump messages, check RX ranges, and compare loopback results.

## Control flow
When a matching SPI device probes, optional mode flags are applied through `spi_setup()`, then `spi_test_run_tests()` executes the table. The runner allocates large TX/RX buffers, iterates tests, lengths, and alignments, creates concrete `spi_message` objects, translates pseudo pointers into real buffers, fills TX/RX patterns, executes via `spi_sync()` unless simulation is enabled, and checks actual length, RX range integrity, loopback data, and elapsed time. Exported functions allow other SPI tests to reuse this execution engine.

## Dependencies
The file depends on the SPI core, `spi-test.h`, vmalloc/kzalloc allocation, list sorting, ktime, module parameters, and OF matching. Source-visible module wiring uses `module_spi_driver(spi_loopback_test_driver)`, `MODULE_DEVICE_TABLE(of, spi_loopback_test_of_match)`, and exported test helpers.

## Integration points
It registers an SPI driver named `spi-loopback-test` with default compatible `linux,spi-loopback-test`, overridable through a module parameter. It can request controller loopback via `SPI_LOOP` and no-chip-select via `SPI_NO_CS`.

## Risks
The tests mutate copied transfer templates, so pointer translation must be correct for pseudo-address encodings. Range checking scans a large buffer byte-by-byte and may be noisy on failures. Loopback expectations require actual physical or controller loopback; without loopback it only validates RX write ranges and message accounting. Some failures depend on controller DMA alignment and timing, so results can be hardware-sensitive.

## Test/build signals
Source-level build signals include the SPI-driver declaration, OF table export, module parameters, and `EXPORT_SYMBOL_GPL()` for the reusable test helpers. Runtime logs announce execution and final return status. Useful run modes include `simulate_only=1`, `dump_messages=1..3`, `loopback=1`, `loop_req=1`, `run_only_test=N`, and `run_only_iter_len=N`.
