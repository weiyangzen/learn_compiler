# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/fexit_stress.c

## Purpose
Stress-tests repeated fexit attach/detach or high-volume fexit program loading.

## Important APIs/data structures
Uses `bpf_util.h`, fexit skeleton/object APIs, and loop counts controlled by the test harness or constants.

## Control flow
The test repeatedly loads, attaches, triggers, and/or detaches fexit programs to exercise trampoline resource management under stress.

## Dependencies
Requires fexit trampoline support, BTF target availability, generated BPF objects, and enough kernel resources for repeated attachments.

## Integration points
Exercises lifecycle robustness of tracing program attachment rather than one-shot correctness only.

## Risks
Stress loops can expose resource limits or slow kernels; failures may be environmental if limits are low.

## Test/build signals
Success is completing all iterations without attach/load/detach errors or leaked state assertions.
