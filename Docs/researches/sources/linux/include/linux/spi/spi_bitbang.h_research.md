# Research: sources/linux/include/linux/spi/spi_bitbang.h

## Purpose
This header defines the helper framework used by software or simple hardware SPI controllers that implement transfers by bit-banging or custom buffer callbacks.

## Important APIs/data structures
`spi_bb_txrx_word_fn` describes per-word transfer callbacks. `struct spi_bitbang` stores lock/busy/DMA flags, extra mode flags, a backing `spi_controller`, setup/chipselect/MOSI-idle/txrx-buffer callbacks, per-mode word transfer callbacks, and an optional line-direction callback. Public helpers include `spi_bitbang_setup()`, `spi_bitbang_cleanup()`, `spi_bitbang_setup_transfer()`, `spi_bitbang_start()`, `spi_bitbang_init()`, and `spi_bitbang_stop()`.

## Control flow
A controller driver initializes `spi_bitbang`, fills callbacks, initializes or starts the helper, and the framework drives setup, chip-select assertion, buffer transfer, and stop/cleanup paths.

## Dependencies
It depends on workqueue declarations and SPI core types supplied by included context.

## Integration points
The header connects GPIO/simple controllers to the SPI core while reusing common queueing and transfer setup logic.

## Risks
Callback implementations must obey SPI mode semantics and chip-select polarity. Line direction is relevant for 3-wire or bidirectional buses. Bit-banged transfers can be timing-sensitive and CPU-intensive.

## Test/build signals
Build signals include bitbang controller drivers compiling. Runtime signals include correct mode-specific word transfer, chip-select behavior, and start/stop queue processing.
