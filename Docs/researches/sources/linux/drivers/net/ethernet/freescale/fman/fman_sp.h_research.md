# Research: sources/linux/drivers/net/ethernet/freescale/fman/fman_sp.h

## Purpose
Defines shared FMan storage profile constants, bit fields, and buffer-prefix structures used by FMan port setup code.

## Important APIs/data structures
Important constants include `ILLEGAL_BASE`, default prefix alignment, external buffer pool flags, DMA attribute flags, scatter/gather disable, and register field shifts. `struct fman_sp_int_context_data_copy` describes copied internal context offset and size. `struct fman_sp_buf_margins` describes external buffer head/tail margins. `struct fman_sp_buffer_offsets` records data, parser result, timestamp, and hash offsets.

## Control flow
The header has no executable control flow. It provides the contract implemented by `fman_sp.c` and consumed by port initialization.

## Dependencies
Includes `fman.h` and Linux integer types. The structures depend on FMan concepts such as buffer-prefix content and external buffer pools defined outside this header.

## Integration points
`fman_port.c` uses the flags when programming BMI external buffer pools and DMA attributes, and uses the offset structures for timestamp/hash retrieval APIs.

## Risks
Values are hardware ABI constants. Incorrect flag or shift values would silently program BMI/QMI registers incorrectly. `ILLEGAL_BASE` is used as a sentinel, so consumers must keep it distinct from valid offsets.

## Test/build signals
Compile-time signal is successful inclusion by `fman_sp.c` and `fman_port.c`. Runtime signal is correct buffer prefix alignment, valid data offsets, and no `-EINVAL` from hash/timestamp offset access when requested.
