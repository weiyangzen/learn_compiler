# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_direct_stack_access_wraparound.c

## Purpose
This file checks that direct stack pointer arithmetic cannot exploit 32-bit wraparound to access outside the BPF stack. It targets large positive offsets that could wrap when truncated.

## Important APIs/Data Structures
It contains three naked socket programs that manipulate `r10` frame-pointer-derived addresses. The tests use immediate offsets near `INT_MAX` and `1 << 30` boundaries.

## Control Flow
Each program derives a stack pointer, applies large arithmetic, and attempts memory access. The verifier is expected to reject the pointer expression before any runtime behavior matters.

## Dependencies
Dependencies are limited to BPF UAPI headers, libbpf helper macros, and `bpf_misc.h`. The behavior depends on verifier arithmetic overflow and stack bounds checks.

## Integration Points
The verifier harness consumes failure annotations and expected messages referencing frame-pointer arithmetic and out-of-range stack pointer offsets. One unprivileged message differs by using the unprivileged pointer arithmetic path.

## Risks
Boundary constants make the test sensitive to internal verifier representation of pointer offsets. Wording changes in stack pointer diagnostics can break the harness.

## Test/Build Signals
All three programs should fail verification. There are no expected successful runtime executions from this source.
