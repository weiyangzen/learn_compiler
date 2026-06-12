# Research: sources/linux/drivers/media/dvb-frontends/mb86a16_priv.h

## Purpose
This private header names MB86A16 register addresses and bit fields used by `mb86a16.c`. It is the local register map for transport stream output, FEC, AGC, symbol-rate, AFC, DiSEqC/tone, frequency, status, and monitor registers.

## Important APIs/data structures
- Register address macros include `MB86A16_TSOUT`, `MB86A16_FEC`, `MB86A16_AGC`, `MB86A16_SRATE1` through `MB86A16_SRATE3`, `MB86A16_RESET`, `MB86A16_STATUS`, `MB86A16_BER*`, `MB86A16_DCC*`, `MB86A16_TONEOUT*`, `MB86A16_FREQ*`, `MB86A16_AFC*`, `MB86A16_SEQMODE`, `MB86A16_SIG*`, and `MB86A16_VERSION`.
- Bit masks describe fields for TS output mode, FEC enables, AGC control, symbol-rate decimation, DiSEqC command control, and tone output.
- The header is macro-only and defines no functions or structures.

## Control flow
There is no executable control flow. The driver uses these constants to build register writes and decode register reads throughout initialization, tuning, signal detection, BER/CNR reads, and DiSEqC/tone handling.

## Dependencies
The header has only include guards and does not include other files. It is consumed after DVB and kernel types are already included by the C file.

## Integration points
Its integration point is exclusively the MB86A16 implementation. Keeping this map private avoids exposing raw register programming details to board drivers, which only use `mb86a16.h`.

## Risks
Register macros are hardware-facing constants. Typos or wrong bit positions can cause silent tuning failures. A few macro names use inconsistent capitalization, such as `Mb86A16_TSOUT_EDGE` and `Mb86A16_FEC_RSEN`, which increases the chance of accidental duplicate or missed references. Some helper code in `mb86a16.c` also writes literal addresses not represented here, so the private map is incomplete.

## Test/build signals
Build coverage is any successful compile of `mb86a16.c` with this header. Runtime validation comes from attach id reads, successful symbol-rate/frequency programming, and working BER/status/DiSEqC paths that exercise the named registers.
