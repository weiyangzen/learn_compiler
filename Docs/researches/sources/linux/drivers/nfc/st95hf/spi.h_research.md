# Research: sources/linux/drivers/nfc/st95hf/spi.h

## Purpose
This header defines the private SPI transport contract between the ST95HF core driver and the ST95HF SPI helper implementation.

## Important APIs/Data Structures
It defines ST95HF SPI control bytes `ST95HF_COMMAND_SEND`, `ST95HF_COMMAND_RESET`, `ST95HF_COMMAND_RECEIVE`, reset command length, `enum req_type` with `SYNC` and `ASYNC`, and `struct st95hf_spi_context`. The context stores `req_issync`, `struct spi_device *spidev`, `struct completion done`, and `struct mutex spi_lock`.

The declared APIs are `st95hf_spi_send()`, `st95hf_spi_recv_response()`, and `st95hf_spi_recv_echo_res()`.

## Control Flow
The header itself has no runtime control flow, but its types define the synchronization model: synchronous sends set `req_issync` and wait on `done`, while asynchronous sends leave response collection to the core driver's threaded IRQ.

## Dependencies
It includes `<linux/spi/spi.h>` and relies on kernel completion and mutex types visible through included kernel headers in users of the header.

## Integration Points
`core.c` embeds `struct st95hf_spi_context` in `struct st95hf_context` and initializes the completion and mutex during probe. `spi.c` implements the declared helpers and exports them for the core driver.

## Risks
The header exposes low-level command constants and the synchronization flag directly to the core driver, so the IRQ handler and SPI helper must keep `req_issync` semantics aligned. No size metadata is carried with receive buffers, so buffer sizing remains a caller responsibility.

## Test/Build Signals
Successful compilation of `core.c` and `spi.c` validates declarations, enum values, and context fields. Runtime tests should verify the sync/async split, reset command construction, and response receive command use.
