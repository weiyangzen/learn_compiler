# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_store_release.c

## Purpose
This file tests the verifier and runtime semantics for BPF atomic store-release operations. It validates 8/16/32/64-bit store-release to stack memory, invalid register use, pointer write restrictions, alignment, and pointer-leak behavior into stack versus map memory.

## Important APIs/Data Structures
The key API is encoded with raw `BPF_ATOMIC_OP(..., BPF_STORE_REL, ...)` instructions emitted through `__imm_insn`. The file is gated by `CAN_USE_LOAD_ACQ_STORE_REL`; otherwise it emits a dummy socket test. It defines `map_hash_8b` for map-value store-release leak testing and uses context types such as `__sk_buff`, `xdp_md`, `sk_reuseport_md`, and flow dissector flow keys.

## Control Flow
Width-specific success tests store a constant to `r10` stack memory using store-release, reload the value, and return `0` if it matches. Negative tests emit store-release with an uninitialized source register, uninitialized destination register, scalar destination, misaligned stack offset, context pointer destination, packet pointer destination, flow-keys pointer destination, socket pointer destination, and invalid register `R15`. Leak tests store a context pointer into stack, which is accepted, and into map memory, which is rejected for unprivileged mode.

## Dependencies
The file depends on `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, kernel filter instruction macros, and `bpf_misc.h`. It depends on compiler, feature, and JIT support for load-acquire/store-release instructions.

## Integration Points
It integrates with verifier atomic instruction validation, memory-region write permissions, pointer leak prevention, unprivileged restrictions, and stack alignment checking. XDP, flow dissector, sk_reuseport, and socket sections exercise different destination pointer classes.

## Risks
Atomic memory-ordering instructions are relatively new and feature-gated, so build coverage may collapse to the dummy test if the environment lacks support. Raw `.8byte` instruction emission makes tests compact but easy to misread. Pointer leak expectations differ by destination and privilege level and must stay aligned with verifier security policy.

## Test/Build Signals
On supported builds, success tests return `0` after reading back stored values. Failure tests should reject with messages such as `R2 !read_ok`, invalid scalar memory access, misaligned stack access, `BPF_ATOMIC stores into R1 ctx is not allowed`, and pointer-leak diagnostics. On unsupported builds, only the dummy test is expected to load.
