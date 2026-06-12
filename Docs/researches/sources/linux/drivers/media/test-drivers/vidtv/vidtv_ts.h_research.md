# Research: sources/linux/drivers/media/test-drivers/vidtv/vidtv_ts.h

## Purpose
This header defines the MPEG-TS packet constants, packed TS header/adaptation structures, and helper function prototypes used by vidtv packetizers.

## Important APIs/Data Structures
- Constants define sync byte, packet length, payload length, null PID, continuity counter maximum, last valid PID, and stuffing byte.
- `struct vidtv_mpeg_ts_adaption` models the adaptation field flags and optional PCR bytes.
- `struct vidtv_mpeg_ts` models the fixed TS packet header and 184-byte payload area.
- `struct pcr_write_args` and `struct null_packet_write_args` define writer arguments.
- Public helpers are `vidtv_ts_inc_cc`, `vidtv_ts_null_write_into`, and `vidtv_ts_pcr_write_into`.

## Control Flow
Higher layers use this header to prepare packet writer arguments and call the TS helpers whenever PSI, PES, PCR, or bitrate stuffing packets must be emitted into a caller-owned buffer.

## Dependencies
The header only depends on Linux types. Its packed structures are consumed by `vidtv_ts.c` and other vidtv packetization code, so field layout is part of the local ABI.

## Integration Points
`vidtv_psi.c`, PES writers, and mux code share these constants for packet size, payload size, PID limits, and continuity counter handling. PCR helpers integrate with mux timing and PMT PCR PID selection.

## Risks
Manual use of packed TS structures can produce invalid streams if callers bypass helpers or misuse bitfields. The fixed payload length assumes standard 188-byte TS packets. Continuity counters must be managed per PID outside this header.

## Test/Build Signals
Compilation validates structure and prototype consistency. Runtime validation should inspect generated TS for sync byte alignment, valid null packets, valid PCR packets, and expected continuity counter behavior.
