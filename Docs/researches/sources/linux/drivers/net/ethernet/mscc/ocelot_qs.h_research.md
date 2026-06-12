# Research: sources/linux/drivers/net/ethernet/mscc/ocelot_qs.h

## Purpose

This header defines Queue System extraction and injection register bitfields used by the Ocelot packet I/O paths. It is a register contract, not an implementation file.

## Important APIs/Data Structures

- Extraction status words include `XTR_EOF_0` through `XTR_EOF_3`, `XTR_PRUNED`, `XTR_ABORT`, `XTR_ESCAPE`, `XTR_NOT_READY`, and `XTR_VALID_BYTES()`.
- Extraction registers include group configuration, read register, frame pruning, and extraction configuration bitfields.
- Injection registers include group configuration, write register, injection control, status, and error bitfields.
- Bitfield macros follow the common `FIELD(x)`, `FIELD_M`, and `FIELD_X(x)` pattern for encoding, masks, and decoding.

## Control Flow

There is no executable control flow. Users compose values with these macros and pass them to Ocelot register helpers. In this subset, `ocelot_fdma_start()` uses `QS_INJ_GRP_CFG_MODE()`, `QS_INJ_CTRL_GAP_SIZE()`, and `QS_XTR_GRP_CFG_MODE()` to switch the queue system into DMA injection/extraction mode.

## Dependencies

The macros depend on Linux `BIT()` and `GENMASK()` availability through included upstream headers in consuming files. Endianness is noted by the `TODO handle BE` comment for extraction status constants.

## Integration Points

FDMA setup in `ocelot_fdma.c` directly uses this header. Non-FDMA injection/extraction helpers elsewhere in the Ocelot core are also natural consumers of the extraction status and injection control definitions.

## Risks

The endianness TODO signals that extraction status constants may not be portable as-is to big-endian handling. Since this is a raw register header, incorrect bit positions or mode values would produce low-level packet I/O failures that are hard to diagnose from higher layers.

## Test/Build Signals

Build signals are successful compilation of FDMA and any queue-system users. Runtime signals include successful switch to DMA mode, no injection FIFO errors, correct extraction EOF/abort/pruned interpretation, and valid packet lengths from `XTR_VALID_BYTES()` in non-FDMA paths.
