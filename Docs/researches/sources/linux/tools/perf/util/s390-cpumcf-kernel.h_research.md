# Research: sources/linux/tools/perf/util/s390-cpumcf-kernel.h

## Purpose
`s390-cpumcf-kernel.h` mirrors kernel data formats and constants for s390 CPU Measurement Counter Facility raw diagnostic samples. Perf uses it to validate and display counter-set raw data.

## Important APIs/data structures
Constants include diagnostic entry id `S390_CPUMCF_DIAG_DEF`, event ids `PERF_EVENT_CPUM_CF_DIAG`, `PERF_EVENT_CPUM_SF_DIAG`, `PERF_EVENT_PAI_CRYPTO_ALL`, and `PERF_EVENT_PAI_NNPA_ALL`, plus counter-set ids such as `CPUMF_CTR_SET_BASIC`, `USER`, `CRYPTO`, `EXT`, and `MT_DIAG`. `struct cf_ctrset_entry` describes an 8-byte counter-set header. `struct cf_trailer_entry` describes the 64-byte trailer with alert flags, counter versions, CPU speed, timestamp, program usage fields, TOD base, and machine type.

## Control flow
The header itself has no executable flow. Consumers parse big-endian raw bytes into these layouts, validate the `def` field, calculate counter payload size from `ctr`, and interpret the final non-counter-set block as a trailer.

## Dependencies
It is self-contained apart from standard integer type assumptions and bitfield layout expectations. The main consumer in this file set is `s390-sample-raw.c`.

## Integration points
The constants identify raw events in s390 sample display and auxtrace paths. The structures define the binary contract between s390 kernel-generated perf samples and perf userspace decoders.

## Risks
Bitfield ordering and endian conversion are architecture-sensitive. Consumers must convert all multibyte fields from big endian and avoid assuming host bitfield layout for raw on-disk bytes. Kernel format changes require synchronized updates.

## Test/build signals
Signals include successful s390 builds, raw dump tests for CPUM CF diagnostic events, trailer flag decoding, counter-set sizing, and PAI event id handling.
