# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_masking.c

## Purpose
This file tests verifier range reasoning for masked scalar values used around stack accesses. It contains a sequence of out-of-bounds and in-bounds masking cases that should all verify safely and return deterministic values.

## Important APIs/Data Structures
The source uses socket-section naked programs with `__description`, `__success`, `__success_unpriv`, and `__retval`. The data structure under test is the implicit BPF stack and verifier scalar range metadata after `AND`, shifts, adds, and comparisons.

## Control Flow
Each program creates or derives a scalar, masks it with constants, applies arithmetic, and uses the resulting range to decide whether stack or memory access remains within verifier-approved bounds. The first group is labeled out-of-bounds but returns zero after guarded paths; the latter group confirms that specific masked values remain provably in bounds and returns values such as `4`, `0xfffffffe`, `0xabcde`, and `46`.

## Dependencies
The tests depend on verifier tnum/range tracking, ALU32 and ALU64 mask propagation, branch refinement, stack bounds checking, and unprivileged verifier equivalence.

## Integration Points
It integrates as a pure verifier fixture under the socket program type. No maps or helpers are needed; the harness validates load success and expected return values.

## Risks
The assembly is intentionally repetitive and sensitive to constants. Small changes to masks or comparison order can alter verifier range proofs. Because every case is expected to succeed, a regression may show up only as a changed return value or unexpected verifier rejection.

## Test/Build Signals
All programs should load in privileged and unprivileged modes. Return-value annotations are the main signal, especially nonzero returns in the in-bounds group.
