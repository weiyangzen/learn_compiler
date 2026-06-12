# Research: sources/linux/tools/perf/util/bpf-utils.h

## Purpose
Declares BPF utility helpers and the linearized BPF program info format used by perf.

## Important APIs/Data Structures
`ptr_to_u64()` normalizes pointers for BPF ABI fields. `LIBBPF_CURRENT_VERSION_GEQ()` compares compile-time libbpf versions, and `HAVE_LIBBPF_STRINGS_SUPPORT` is enabled for libbpf 1.7 or newer. `enum perf_bpil_array_types` enumerates supported `bpf_prog_info` arrays. `struct perf_bpil` stores info length, trailing data length, included array mask, copied `struct bpf_prog_info`, and contiguous data.

## Control Flow
The header contains preprocessor control flow. All declarations are available only under `HAVE_LIBBPF_SUPPORT`; otherwise this header contributes only `ptr_to_u64()`.

## Dependencies
It depends on libbpf headers when BPF support is enabled and on BPF kernel ABI definitions pulled through libbpf.

## Integration Points
`bpf-event.c` consumes `struct perf_bpil` records stored in `perf_env`. The offset conversion helpers support writing those records to perf.data and restoring pointers after reading.

## Risks
The enum order must stay aligned with the descriptor table in `bpf-utils.c`. Compile-time libbpf feature detection controls metadata string formatting in BPF event code, so builds with older libbpf intentionally omit that feature.

## Test/Build Signals
Build should be checked with libbpf enabled and disabled, and with libbpf versions on both sides of 1.7. Runtime validation belongs to the `.c` helpers and should confirm array masks and pointer/offset conversions.
