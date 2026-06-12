# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_xadd.c

## Purpose
This verifier fixture tests atomic add (`lock ... +=`) behavior on stack, map values, and packet data. It also checks that atomic operations do not corrupt source and destination registers.

## Important APIs/Data Structures
It defines `map_hash_8b`, a one-entry hash map with 8-byte values. The tests use `bpf_map_lookup_elem`, `struct xdp_md` packet bounds, and verifier annotations for alignment, packet atomic-store rejection, and expected return values.

## Control Flow
The first two tests perform unaligned 32-bit atomics on stack and map memory and expect verifier rejection. The XDP test bounds-checks packet data, writes initial packet words, then attempts atomic adds into packet memory and expects rejection because atomics into packets are disallowed. The last two tc programs run repeated stack atomics and verify `r0` and `r10` copies are not mangled.

## Dependencies
Dependencies include libbpf helper macros, `bpf_misc.h`, `BPF_F_ANY_ALIGNMENT`, `struct xdp_md` offsets, and the verifier's atomic memory access rules.

## Integration Points
These are verifier selftest programs under `tc` and `xdp` sections. They validate both rejected unsafe atomic accesses and accepted register-preservation behavior.

## Risks
Atomic instruction validation is architecture-sensitive in generated code, though the naked assembly keeps the bytecode stable. Error strings around misalignment and packet stores remain brittle.

## Test/Build Signals
Expected signal is failure for unaligned stack/map atomics and packet atomics, and success with return value `3` for the source/destination preservation cases.
