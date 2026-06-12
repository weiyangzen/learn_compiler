# Research: sources/linux/arch/arm/probes/kprobes/test-core.h

## Purpose
This header defines the DSL used by the ARM kprobes test suite. It provides the metadata layout for test arguments, global flags controlling scenario generation, and a large set of macros that emit self-describing inline-assembly test cases consumed by `test-core.c`.

## Important APIs/Data Structures
- Global controls: `kprobe_test_flags`, `kprobe_test_cc_position`, `TEST_FLAG_NO_ITBLOCK`, `TEST_FLAG_FULL_ITBLOCK`, and `TEST_FLAG_NARROW_INSTR`.
- Test memory sizing: `TEST_MEMORY_SIZE`.
- Metadata structures:
  - `struct test_arg`
  - `struct test_arg_regptr`
  - `struct test_arg_mem`
  - `struct test_arg_end`
- Argument type and flag constants such as `ARG_TYPE_REG`, `ARG_TYPE_PTR`, `ARG_TYPE_MEM`, `ARG_FLAG_SUPPORTED`, `ARG_FLAG_UNSUPPORTED`, `ARG_FLAG_THUMB`, and `ARG_FLAG_ARM`.
- Test-case construction macros:
  - framing: `TESTCASE_START`, `TESTCASE_END`, `TEST_GROUP`
  - metadata: `TEST_ARG_*`, `TEST_ARG_END`
  - instruction placement: `TEST_INSTRUCTION`, `TEST_BRANCH_F`, `TEST_BRANCH_B`, `TEST_BRANCH_FX`, `TEST_BRANCH_BX`
  - high-level shorthands: `TEST`, `TEST_UNSUPPORTED`, `TEST_SUPPORTED`, `TEST_R*`, `TEST_P*`, `TEST_BF*`, `TEST_BB*`, `TEST_X`, `TEST_RMASKED`
- Shared constants such as `VAL1`, `VAL2`, `HH1`, `HH2`, and spacing macros used by branch tests.

## Control Flow
The macros in this header emit two things together:
1. inline data describing initial register/memory setup, expected support status, and code offsets
2. the executable instruction snippet to be run by the harness

`test-core.c` enters each generated case via `__kprobes_test_case_start`, parses the metadata layout defined here, and later exits through the ISA-specific `__kprobes_test_case_end_*` stubs. The flags encoded by `TEST_ARG_END` tell the harness whether the case should be probed, rejected, or run in ARM/Thumb mode.

## Dependencies
- Linux kernel logging helpers and stringification macros.
- Build-time `CONFIG_THUMB2_KERNEL` to choose `NORMAL_ISA`.
- ARM CPSR bit definitions used by shared constants in the harness.

## Integration Points
- `test-arm.c` and `test-thumb.c` are almost entirely written in terms of this DSL.
- `test-core.c` relies on the exact metadata structure and code-offset conventions emitted by these macros.
- The values and argument types defined here influence how the harness synthesizes initial register state and memory.

## Risks
- The DSL is powerful but brittle. Inline assembly labels, offsets, and encoded metadata must stay in sync with the parser in `test-core.c`.
- `ARG_FLAG_THUMB` and `ARG_FLAG_ARM` intentionally use numeric values 16 and 32 so they can be concatenated with `TEST_ISA`; that coupling is non-obvious.
- Because many high-level macros expand into control-flow scaffolding, review of emitted code is difficult without carefully tracing the macro layers.

## Test/Build Signals
- This header is the schema for all generated probe-simulation tests in the subset.
- Changes here would have broad fallout across both ARM and Thumb test sources and the harness parser.
