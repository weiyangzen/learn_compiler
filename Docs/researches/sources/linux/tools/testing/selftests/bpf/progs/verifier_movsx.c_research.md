# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_movsx.c

## Purpose
This file tests sign-extension move instructions introduced for newer BPF CPU targets. It validates MOV32SX and MOV64SX semantics, range refinement after sign extension, pointer-safety restrictions, and variable-offset loop behavior.

## Important APIs/Data Structures
The source uses socket-section naked programs guarded by architecture and Clang-version checks. It uses sign-extension assembly forms such as `w0 = (s8)w0`, `r0 = (s32)r0`, helpers `bpf_get_prandom_u32` and `bpf_trace_printk`, and `SPEC_V1` xlated expectations for unprivileged masking.

## Control Flow
Initial tests return constants after sign-extending 8, 16, or 32-bit values. Range tests apply sign extension to random values and branch on signed limits to prove the verifier understands the resulting range. Negative tests sign-extend the frame pointer `r10`, create an infinite loop using an unbounded sign-extended stack byte, or use sign-extended variable offsets in paths that should be safely eliminated.

## Dependencies
Coverage depends on CPUv4 instruction support, compiler/JIT feature guards, verifier scalar-range modeling for sign-extension operations, and unprivileged speculative-execution hardening.

## Integration Points
The test integrates with verifier return-value checks and, under feature gates, xlated output expectations. When the feature is unavailable, a dummy socket test preserves buildability.

## Risks
Feature gating is the main coverage risk. The file can silently test only the dummy path on unsupported toolchains. Pointer sign-extension diagnostics and unprivileged hardening output are also likely to change if verifier policy evolves.

## Test/Build Signals
Expected signals include return values such as `0x23`, `0xffffff23`, `-2`, and `-1`, failure for `R10 sign-extension part of pointer`, failure for `infinite loop detected`, and success for bounded variable-offset sign-extension cases.
