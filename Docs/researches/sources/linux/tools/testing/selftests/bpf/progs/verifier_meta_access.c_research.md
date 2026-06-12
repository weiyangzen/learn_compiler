# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_meta_access.c

## Purpose
This file validates XDP metadata pointer bounds checking. It distinguishes legal access between `data_meta` and `data`, invalid negative movement before metadata, invalid comparisons against `data_end`, and helper invalidation after `bpf_xdp_adjust_meta`.

## Important APIs/Data Structures
The programs use `SEC("xdp")`, naked assembly, `struct xdp_md` offsets for `data_meta`, `data`, and `data_end`, and the helper `bpf_xdp_adjust_meta`. Later cases use atomic stack arithmetic to create bounded variable offsets.

## Control Flow
Each test loads XDP metadata and packet data pointers, derives a candidate access pointer, performs bounds checks, and then attempts an 8-bit load. Successful cases prove `data_meta + size <= data`. Failure cases use a negative offset, validate against `data_end` instead of `data`, invalidate registers via `bpf_xdp_adjust_meta`, compare against the wrong derived bound, or exceed the metadata limit by one.

## Dependencies
The fixture depends on verifier packet/meta pointer classes, pointer invalidation after XDP metadata adjustment, arithmetic range tracking, and context field offset definitions from `linux/bpf.h`.

## Integration Points
It integrates as XDP verifier tests and relies on expected diagnostics such as `invalid access to packet`, `R0 min value is negative`, and `R3 !read_ok`.

## Risks
Metadata and packet pointer rules are subtle: comparing a metadata pointer to `data_end` can look safe but is intentionally rejected. Reordering arithmetic can change which register carries the verifier proof.

## Test/Build Signals
Successful tests return zero. Expected failures include negative minimum range, invalid packet access, and read-after-helper invalidation diagnostics.
