# Research: sources/linux/drivers/char/xilinx_hwicap/fifo_icap.c

## Purpose
Implements the FIFO-based HWICAP backend. Instead of staging through BRAM, it pushes configuration words into a write FIFO and pulls readback words from a read FIFO while driving the HWICAP control register set.

## Important APIs/Data Structures
- FIFO helpers: `fifo_icap_fifo_write()`, `fifo_icap_fifo_read()`, `fifo_icap_write_fifo_vacancy()`, and `fifo_icap_read_fifo_occupancy()`.
- Transfer starters: `fifo_icap_start_config()` and `fifo_icap_start_readback()`.
- Exported backend operations: `fifo_icap_set_configuration()`, `fifo_icap_get_configuration()`, `fifo_icap_get_status()`, `fifo_icap_reset()`, and `fifo_icap_flush_fifo()`.
- Register and bit-mask constants defining CR, SR, FIFO occupancy, and interrupt bits.

## Control Flow
Writes first reject busy hardware, then loop until all words are transferred: poll for FIFO vacancy, push as many words as possible, and kick configuration processing. Reads similarly reject busy hardware, break the request into transactions bounded by `XHI_MAX_READ_TRANSACTION_WORDS`, set the read size, start readback, poll for FIFO occupancy, and drain the returned words. Both directions use retry-based polling and report `-EIO` or `-EBUSY` on failure. Reset and FIFO flush toggle bits in the control register to reinitialize device state.

## Dependencies
- Shared frontend state from `xilinx_hwicap.h`.
- Big-endian MMIO accessors and device logging through `drvdata->dev`.
- Frontend selection through the `fifo_icap_config` table in `xilinx_hwicap.c`.

## Integration Points
This file is the alternate hardware backend selected by device-tree match data. Its exported routines satisfy the same `hwicap_driver_config` contract as the BRAM-buffered backend, allowing the character-device frontend to stay transport-agnostic.

## Risks
The implementation relies on polling occupancy/vacancy registers correctly; stale values or hardware that never advances will trap callers in retry loops until timeout. Reads are chunked to respect a hardware limit, so mistakes in the chunking logic would silently corrupt long readbacks. Unlike the buffer backend, this file exposes a `flush_fifo()` helper, but the common frontend does not use it directly, so recovery semantics differ between backends.

## Test/Build Signals
Build signals are clean linkage against the shared driver config table and matching declarations in `fifo_icap.h`. Runtime signals include successful streaming reads/writes across FIFO boundaries, proper behavior near the max transaction size, and reliable reset behavior after induced timeouts.
