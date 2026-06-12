# Research: sources/linux/arch/arm/probes/kprobes/test-thumb.c

## Purpose
This file defines the Thumb-mode instruction simulation test corpus for ARM kprobes. It covers both 16-bit Thumb and 32-bit Thumb-2 instruction classes, including IT blocks, interworking, load/store families, branches, arithmetic, multiply, and selected coprocessor/SIMD-related encodings.

## Important APIs/Data Structures
- `kprobe_thumb16_test_cases()` emits the narrow Thumb test corpus.
- `kprobe_thumb32_test_cases()` emits the wide Thumb-2 test corpus.
- Helper macros unique to this file include:
  - `DONT_TEST_IN_ITBLOCK`
  - `CONDITION_INSTRUCTIONS`
  - `TEST_ITBLOCK`
  - `TEST_THUMB_TO_ARM_INTERWORK_P`
- The file relies on the DSL in `test-core.h` for concrete case emission.
- `TEST_GROUP(...)` sections show the main coverage areas. For Thumb16 they include shift/add/sub/move/compare, data processing, special data and branch/exchange, literal loads, load/store, PC/SP-relative address generation, miscellaneous instructions, load/store multiple, conditional branch/SVC, unconditional branch, and IT-block testing. For Thumb32 they include load/store multiple, double/exclusive and table branch, shifted-register and modified-immediate data processing, plain binary immediate data processing, branches and control, store/load single data item, memory hints, register data processing, parallel add/sub, miscellaneous operations, multiply families, divide/long multiply, coprocessor instructions, and IT-block testing.

## Control Flow
The two exported functions configure harness flags and then emit hundreds of Thumb test descriptors and code snippets. Some helper macros intentionally vary the CPSR IT-state behavior:
- `DONT_TEST_IN_ITBLOCK` suppresses IT-state scenario generation for instructions where it is not meaningful or valid.
- `CONDITION_INSTRUCTIONS` tells the harness where to read an embedded condition code.
- `TEST_ITBLOCK` emits explicit IT instruction sequences so the harness can test instruction semantics under many ITSTATE combinations.

The harness in `test-core.c` later parses and executes these emitted cases, alternating unprobed and probed runs and checking coverage against the Thumb decode tables.

## Dependencies
- `test-core.h` for the test DSL.
- ARM opcode formatting helpers such as `__inst_thumb16`.
- Build-time Thumb2 configuration, since this file is only linked for Thumb2 kernels.

## Integration Points
- `test-core.c` calls `kprobe_thumb16_test_cases()` and `kprobe_thumb32_test_cases()` from `run_all_tests()` on Thumb2 builds.
- `actions-thumb.c`, `checkers-thumb.c`, and the Thumb decode tables are the direct behavioral targets.
- The IT-block-specific helpers in this file stress the CPSR/ITSTATE manipulation paths implemented in `actions-thumb.c`.

## Risks
- Thumb encodings are denser and more mode-sensitive than ARM encodings; writing correct unsupported/support expectations is easy to get wrong.
- IT-block scenario generation is subtle. Misuse of `kprobe_test_flags` or `kprobe_test_cc_position` can create misleading results.
- The file spans both 16-bit and 32-bit encodings under one `TEST_ISA` model, so narrow-vs-wide assumptions must be explicit.

## Test/Build Signals
- This file is the primary validation source for Thumb handler behavior and Thumb decode-table coverage in the subset.
- Its explicit IT-block and interworking tests provide strong signals for PC-write and CPSR-state handling correctness in Thumb mode.
