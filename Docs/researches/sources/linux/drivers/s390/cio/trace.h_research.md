# Research: sources/linux/drivers/s390/cio/trace.h

## Purpose
`trace.h` declares trace events for the s390 Common I/O layer. It captures subchannel instruction calls, CHSC request/response metadata, I/O interrupts, adapter interrupts, and channel report words.

## Important APIs and Data Structures
- Declares event classes for SCHIB-bearing events and SCHID-only events.
- Defines trace events for `s390_cio_stsch`, `s390_cio_msch`, `s390_cio_tsch`, `s390_cio_tpi`, `s390_cio_ssch`, `s390_cio_csch`, `s390_cio_hsch`, `s390_cio_xsch`, `s390_cio_rsch`, `s390_cio_chsc`, `s390_cio_interrupt`, `s390_cio_adapter_int`, and `s390_cio_stcrw`.
- Captures `struct schib`, `struct irb`, `union orb`, CHSC blocks, interruption-code fields, adapter interrupt parameters, and CRW fields.

## Control Flow
- Tracepoint fast-assign blocks copy relevant fields from hardware data structures into trace entries.
- Print formats render compact identifiers such as `cssid.ssid.schno`, condition codes, SCSW fields, path masks, and CHPID data.

## Dependencies
- Depends on Linux tracepoint infrastructure, s390 CRW/CHPID/SCHID definitions, CIO and ORB headers, and lowcore access for TPI fallback data.
- `trace.c` instantiates these declarations.

## Integration Points
- `ioasm.c` emits instruction tracepoints.
- CIO interrupt handling can use interrupt and adapter interrupt events declared here.
- Operators use these tracepoints for low-level channel-subsystem debugging.

## Risks
- Trace fast-assign copies architecture structures; layout drift in included headers must be reflected here.
- CHSC tracing copies request and response blocks based on embedded lengths, so malformed lengths are bounded by local max constants but still need review.
- Trace events are diagnostic but run in hot paths; field copying must remain lightweight enough for disabled/enabled tracing expectations.

## Test/Build Signals
- Build validates `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` and event syntax.
- Runtime validation is enabling each event and confirming sane payloads for representative STSCH/MSCH/TSCH/TPI/SSCH/CHSC/CRW operations.
