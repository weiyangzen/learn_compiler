# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_ts.c

## Purpose
This file provides low-level MPEG transport stream packet helpers for vidtv. It writes null packets, PCR-only packets, increments continuity counters, and packs PCR values into adaptation fields.

## Important APIs/Data Structures
- `vidtv_ts_inc_cc` wraps the 4-bit continuity counter at `TS_CC_MAX_VAL`.
- `vidtv_ts_null_write_into` emits a stuffed 188-byte null packet using PID `TS_NULL_PACKET_PID`.
- `vidtv_ts_pcr_write_into` emits a TS packet carrying PCR in the adaptation field for a caller-specified PID.
- Internal `vidtv_ts_write_pcr_bits` serializes the PCR base/extension bit layout into the packet buffer.

## Control Flow
Callers pass a buffer, offset, buffer size, PID/continuity counter where applicable, and PCR value. Each writer checks that a full packet fits, initializes a TS header/adaptation structure, writes payload or stuffing bytes, increments continuity counters for real packets, and returns the number of bytes written.

## Dependencies
The implementation depends on kernel byte-order helpers, string/memory operations, printk, and constants/structs from `vidtv_ts.h`. It is used by higher-level PSI/PES/mux code that needs fixed-size TS packet emission.

## Integration Points
PSI and PES packetizers rely on the TS constants and continuity counter semantics defined here. The mux can insert null packets to maintain bitrate and PCR packets to provide timing references for demuxers and decoders.

## Risks
Buffer-boundary checks protect against partial packet writes, but callers must handle zero-byte returns correctly. PCR bit packing is sensitive to the MPEG-TS specification. Continuity counters are caller-owned pointers, so sharing the wrong counter across PIDs would produce invalid stream continuity.

## Test/Build Signals
Build coverage comes from vidtv compilation. Runtime signals include TS analyzers accepting sync bytes, null packet PID, PCR adaptation fields, packet lengths of exactly 188 bytes, and continuity counters that wrap from 15 to 0.
