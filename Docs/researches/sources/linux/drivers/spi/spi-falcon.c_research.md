# Research: sources/linux/drivers/spi/spi-falcon.c

## Purpose
`spi-falcon.c` implements a half-duplex serial flash controller for Lantiq Falcon systems. It is tailored to flash command/address/dummy/data sequences through EBU serial flash registers rather than a general FIFO SPI engine.

## Important APIs/Data Structures
`struct falcon_sflash` stores the cached SFCMD command word and SPI host pointer. Register definitions cover EBU bus read/write configuration, serial flash timing, status, command, address, data, I/O control, and clock control. Internal flags `FALCON_SPI_XFER_BEGIN` and `FALCON_SPI_XFER_END` mark message boundaries for the state machine in `falcon_sflash_xfer()`.

## Control Flow
Probe allocates a SPI host, sets `SPI_MODE_3`, marks the controller half-duplex, installs `setup` and `transfer_one_message`, and registers with devm cleanup. Setup configures the EBU clock to 100 MHz or 50 MHz-derived timing, programs serial clock positions, sets unused IO lines to avoid HOLD/WP assertion, configures EBU bus regions for serial flash, and sets address wrap.

`falcon_sflash_xfer_one()` walks each transfer in a SPI message while holding `ebu_lock` around each low-level transfer. The low-level state machine parses the first TX byte as opcode, then collects up to three address bytes and up to 15 zero dummy bytes. It writes data in little chunks through SFDATA/SFCMD or reads by issuing SFCMD, polling SFSTAT until command completion, and copying bytes out of SFDATA. End-of-message clears KEEP_CS.

## Dependencies
The driver depends on platform SPI APIs, OF matching, Lantiq SoC EBU helpers, `ebu_lock`, and delay/debug facilities. It has no DMA path and no interrupt path.

## Integration Points
Device tree matches `lantiq,sflash-falcon`. It integrates with SPI memory/flash clients through ordinary SPI messages, but the implementation expects common flash message shapes: opcode, optional address/dummy phase, then read or write data. It ignores transfer delay and `cs_change` except for warning.

## Risks
The command parser assumes dummy bytes are zero and address length is at most three bytes, which fits legacy serial flash but not every SPI protocol. The controller is half-duplex and not suitable for arbitrary full-duplex devices. Busy polling under `ebu_lock` can block other EBU users. Error handling depends on SFSTAT command error bits; write paths do not poll every chunk in the same way as reads.

## Test/Build Signals
Build requires Lantiq SoC support and SPI core support. Runtime validation should include JEDEC ID reads, page program, erase/status polling, multi-transfer messages with command/address/read phases, and high/low speed setup. Warnings from `WARN_ON(t->delay.value || t->cs_change)` show unsupported message features being requested.
