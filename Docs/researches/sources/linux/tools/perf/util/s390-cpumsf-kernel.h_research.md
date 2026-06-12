# Research: sources/linux/tools/perf/util/s390-cpumsf-kernel.h

## Purpose
`s390-cpumsf-kernel.h` mirrors kernel data structures for the s390 CPU Measurement Sampling Facility AUX trace format. It defines sampling data entry layouts used by the auxtrace decoder.

## Important APIs/data structures
Constants are `S390_CPUMSF_PAGESZ` and `S390_CPUMSF_DIAG_DEF_FIRST`. `struct hws_basic_entry` represents the basic sampling entry with PSW state bits, address-space state, instruction address, and guest/host program parameters. `struct hws_diag_entry` represents a machine-dependent diagnostic entry. `struct hws_combined_entry` groups basic and diagnostic entries. `struct hws_trailer_entry` describes the per-page trailer with full/alert/timestamp flags, basic/diagnostic entry sizes, overflow count, timestamp bytes, and program usage fields including clock-base data.

## Control flow
The header has no executable flow. `s390-cpumsf.c` uses it to validate 4 KiB sample data blocks, find entry sizes from trailers, decode timestamps, dump fields, and synthesize perf samples.

## Dependencies
It is self-contained but assumes Linux integer aliases such as `u8` are visible through includers. Binary interpretation requires explicit endian handling in consumers.

## Integration points
This is the userspace decoder contract for `PERF_EVENT_CPUM_SF_DIAG` AUXTRACE records. It connects s390 kernel sampling data to perf report's auxtrace infrastructure.

## Risks
The structs contain bitfields across byte boundaries. Host-endian and bitfield layout can differ from the recorded s390 big-endian format, so consumers must normalize fields carefully. Very old hardware may omit descriptor sizes, requiring fallback logic outside the header.

## Test/build signals
Signals include auxtrace decoding tests on sample blocks from multiple s390 machine generations, trailer timestamp conversion, invalid block rejection, and little-endian cross-build handling.
