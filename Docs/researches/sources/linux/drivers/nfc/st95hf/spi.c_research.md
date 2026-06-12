# Research: sources/linux/drivers/nfc/st95hf/spi.c

## Purpose
This file implements the ST95HF-specific SPI transport helpers used by `core.c`. It sends command buffers, waits for synchronous response-ready interrupts, reads normal ST95HF responses, and reads the one-byte echo response.

## Important APIs/Data Structures
The public helper APIs are `st95hf_spi_send()`, `st95hf_spi_recv_response()`, and `st95hf_spi_recv_echo_res()`, all exported with `EXPORT_SYMBOL_GPL`. They operate on `struct st95hf_spi_context`, which provides the SPI device, a completion for synchronous sends, the `req_issync` IRQ coordination flag, and a mutex serializing SPI transfers.

## Control Flow
`st95hf_spi_send()` locks `spi_lock`, marks whether the request is synchronous, sends the caller buffer with `spi_sync()`, and either returns immediately for `ASYNC` or waits up to one second for `done` to be completed by the main driver IRQ handler. `st95hf_spi_recv_response()` first sends the ST95HF receive command and reads two bytes of response header/length, computes the full frame length including long-frame bits, then performs a second SPI read for the remaining payload. `st95hf_spi_recv_echo_res()` sends the receive command and reads a single byte.

## Dependencies
This file depends on the SPI core, completion primitives, mutexes, and constants/types from `spi.h`. It is intentionally transport-only and does not know NFC protocol framing.

## Integration Points
`core.c` calls these helpers for reset, echo/POR, command-template sends, protocol selection, asynchronous data exchange, and IRQ response handling. The synchronous path depends on the main driver's top-half IRQ seeing `spicontext->req_issync` and calling `complete(&done)`.

## Risks
Response reads trust that the caller-provided buffer is large enough for the length decoded from the ST95HF header. If the synchronous response interrupt is lost, `st95hf_spi_send()` holds the SPI lock until its one-second timeout. The helper serializes all SPI transfers with one mutex, so callbacks or IRQ paths must avoid reentrant SPI operations that could deadlock.

## Test/Build Signals
Build requires the ST95HF driver and SPI core headers. Runtime validation should exercise synchronous command/response, asynchronous send without wait, long-frame response decoding, echo response reads, SPI error propagation, and timeout behavior when no response-ready interrupt arrives.
