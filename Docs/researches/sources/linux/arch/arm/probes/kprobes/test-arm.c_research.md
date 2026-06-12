# Research: sources/linux/arch/arm/probes/kprobes/test-arm.c

## Purpose
This file defines the ARM-state instruction simulation test corpus for the kprobes decoder and execution engine. It does not contain the harness itself; instead it emits many inline-assembly test cases organized by instruction class and support expectation.

## Important APIs/Data Structures
- `kprobe_arm_test_cases()` is the single exported entry point that emits all ARM test cases when called from the generic test harness.
- Local helper macros such as `TEST_ARM_TO_THUMB_INTERWORK_R` and `TEST_ARM_TO_THUMB_INTERWORK_P` construct ARM-to-Thumb interworking scenarios.
- The file relies heavily on test DSL macros from `test-core.h`: `TEST`, `TEST_R`, `TEST_RR`, `TEST_P`, `TEST_SUPPORTED`, `TEST_UNSUPPORTED`, `TEST_BF`, `TEST_BB`, and many variants.
- The `TEST_GROUP(...)` sections are the clearest map of coverage. Major groups include data-processing, miscellaneous instructions, halfword multiply, multiply and multiply-accumulate, synchronization primitives, extra load/store instructions, load/store word/byte, parallel add/sub, packing/unpacking/saturation/reversal, signed multiplies, bit field, branch/block transfer, supervisor/coprocessor, unconditional instructions, and memory hints/Advanced SIMD encodings.

## Control Flow
When `kprobe_arm_test_cases()` runs, it sets `kprobe_test_flags` and emits a sequence of test-case descriptors plus executable code snippets. The harness in `test-core.c` later probes the generated instructions, runs them with and without probes across multiple CPSR scenarios, and compares the resulting register/memory state.

The file intentionally mixes:
- supported instructions that must register and execute correctly
- unsupported instructions that must be rejected by probe registration
- branching and interworking cases that verify PC and mode semantics
- boundary stack/store cases that exercise stack-safety logic

## Dependencies
- The inline test DSL and shared constants from `test-core.h`.
- ARM opcode formatting helpers such as `__inst_arm`.
- Build-time architecture macros to include or exclude architecture-version-specific cases.

## Integration Points
- `test-core.c` calls `kprobe_arm_test_cases()` from `run_all_tests()` on non-Thumb builds and drives execution/verification.
- The decode/action/checker implementation files in this subset are the behavioral target of these generated tests.
- Coverage accounting in `test-core.c` maps the emitted instructions back to the decode tables, so this source is part of the structural coverage story rather than only behavioral validation.

## Risks
- The file is macro-dense and intentionally compact. It is easy to add a test that looks valid but encodes the wrong instruction or wrong expectation.
- Architecture-version guards matter. Some unsupported cases are conditional because the ISA meaning changes across ARMv5/v6/v7.
- Because the file is declarative, missing test cases can leave decode-table coverage gaps that only show up through the harness coverage checks.

## Test/Build Signals
- This file is itself a test signal: it is linked only into `test-kprobes` on non-Thumb builds.
- The breadth of `TEST_GROUP` coverage indicates strong behavioral pressure on `actions-arm.c`, `actions-common.c`, `checkers-arm.c`, and the ARM decode tables referenced elsewhere.
