# Research: sources/linux/tools/perf/util/bpf-utils.c

## Purpose
Provides helpers to fetch selected `struct bpf_prog_info` array fields into one contiguous allocation and convert embedded array pointers to file-storable offsets and back.

## Important APIs/Data Structures
Public APIs are `get_bpf_prog_info_linear()`, `bpil_addr_to_offs()`, and `bpil_offs_to_addr()`. `struct bpil_array_desc` describes each supported array by the offset of its pointer, element count, and record size field or fixed size. `struct perf_bpil` from the header wraps metadata, the copied `bpf_prog_info`, and trailing array storage.

## Control Flow
`get_bpf_prog_info_linear()` validates requested array bits, performs an initial `bpf_obj_get_info_by_fd()` to learn counts and sizes, clears unsupported arrays for older kernels, computes aligned trailing data length, allocates a single object, writes array destination pointers into the embedded `bpf_prog_info`, calls the syscall again to fill data, verifies counts/sizes/pointers against the first read, and returns the object. Offset conversion helpers walk included arrays and rewrite pointer fields relative to `data`.

## Dependencies
It depends on libbpf/BPF syscall headers, Linux error/kernel helpers, `bpf-utils.h`, and perf debug logging.

## Integration Points
`bpf-event.c` uses this helper to persist BPF program info in `perf_env`, synthesize symbols, and later print/annotate BPF programs from perf.data.

## Risks
The code relies on offset-based access into `struct bpf_prog_info`, so ABI changes must be guarded by `info_len` checks. Requested data can change between the first and second kernel calls; verification returns `-ERANGE` on mismatch. `data_len` accumulation should remain within allocation-size limits for very large programs/maps.

## Test/Build Signals
Build requires `HAVE_LIBBPF_SUPPORT`. Runtime tests should request each array bit individually and in combination, exercise old-kernel missing fields, verify pointer-to-offset round trips, and confirm mismatch handling when BPF program info changes during collection.
