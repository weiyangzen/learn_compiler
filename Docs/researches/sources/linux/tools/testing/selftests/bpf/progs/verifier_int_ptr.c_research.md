# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_int_ptr.c

## Purpose
This file checks helper arguments that write a `long` through an integer pointer, using `bpf_strtoul` as the representative helper. It focuses on stack initialization, alignment, and available storage size for long-sized writes.

## Important APIs/Data Structures
The source contains naked socket and cgroup/sysctl programs. It calls `bpf_strtoul` with a stack pointer argument intended to receive the parsed long value.

## Control Flow
Programs prepare stack slots with varying initialization and alignment, then call `bpf_strtoul`. Some stack destinations are uninitialized or half-initialized but still acceptable for helper writes; other cases are misaligned or too small and must fail. The final case initializes a full aligned long-sized slot and succeeds.

## Dependencies
It depends on helper argument metadata for `ARG_PTR_TO_LONG`, stack bounds and initialization tracking, and alignment enforcement. It uses BPF UAPI headers, libbpf helper macros, and `bpf_misc.h`.

## Integration Points
The verifier harness checks success for acceptable long output buffers and failure messages for misaligned or undersized stack access. Program type varies between socket and cgroup/sysctl to cover helper availability.

## Risks
Stack initialization rules for output-only helper arguments can be subtle. If `bpf_strtoul` metadata changes, these tests may no longer target the intended pointer-to-long behavior.

## Test/Build Signals
Expected results are successful load for uninitialized, half-initialized, and fully initialized aligned long destinations, with verifier rejection for misaligned and short stack slots.
