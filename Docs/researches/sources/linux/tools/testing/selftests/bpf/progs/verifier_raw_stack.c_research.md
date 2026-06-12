# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_raw_stack.c

## Purpose
This file tests raw stack memory behavior around `bpf_skb_load_bytes`. It covers uninitialized stack reads, helper writes into stack buffers, invalid lengths, stack-bound violations, spilled register corruption, and large but bounded reads.

## Important APIs/Data Structures
The programs use `SEC("socket")` and `SEC("tc")`, naked assembly, `bpf_skb_load_bytes`, and stack slots addressed relative to `r10`. Packet context is used through TC program sections.

## Control Flow
The first socket test reads an uninitialized stack slot without `skb_load_bytes`, which differs for unprivileged loading. TC tests call `bpf_skb_load_bytes` with negative, zero, uninitialized, initialized, spilled-register, out-of-bounds, unbounded, and large length/offset combinations. Some cases prove the helper initializes stack memory; others show that helper writes can corrupt spilled pointers or registers, leading to invalid memory access.

## Dependencies
The suite depends on helper metadata for stack write effects, verifier stack initialization tracking, bounds checking for helper memory arguments, and unprivileged stack-read policy.

## Integration Points
It integrates with TC program verification and packet helper argument validation. The expected diagnostics exercise both memory-size checks and post-helper register/stack state tracking.

## Risks
Stack initialization rules and helper write modeling are subtle. Adjusting buffer offsets or sizes can change whether a spilled pointer is considered clobbered. Diagnostics around unbounded memory access are exact strings.

## Test/Build Signals
Expected failures include negative length, zero-sized read, invalid writes at `off=-513` or `off=-1`, unbounded memory access guidance, and invalid scalar dereferences after spilled-register corruption. Successful cases return zero after valid helper stack writes.
