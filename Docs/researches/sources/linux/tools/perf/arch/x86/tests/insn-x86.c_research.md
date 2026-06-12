# Research: sources/linux/tools/perf/arch/x86/tests/insn-x86.c

## Purpose

`insn-x86.c` implements the perf self-test named "x86 instruction decoder - new instructions". It validates that the kernel-style x86 instruction decoder and the Intel PT instruction classifier agree with the generated instruction corpus for both 32-bit and 64-bit decoding modes.

The file is the runtime consumer of generated test data from `insn-x86-dat-32.c` and `insn-x86-dat-64.c`, plus a few hand-added records for `rdpkru`, `wrpkru`, `erets`, and `eretu`.

## Important APIs and Data Structures

`struct test_data` is the central data shape. It stores raw instruction bytes, expected decoded length, expected relative target value, expected Intel PT operation string, expected branch string, and the assembly representation used in diagnostics.

Important functions are:

- `get_op()` maps strings such as `call`, `ret`, `jcc`, `jmp`, `syscall`, `vmentry`, `erets`, and `eretu` to `INTEL_PT_OP_*` values.
- `get_branch()` maps branch strings to `INTEL_PT_BR_*` values.
- `test_data_item()` decodes one instruction and validates length, Intel PT operation, branch kind, and relative value.
- `test_data_set()` iterates one generated data array until the zero-length terminator.
- `test__insn_x86()` is the perf test entry point.

## Control Flow

`test__insn_x86()` runs `test_data_set(test_data_32, 0)` and then `test_data_set(test_data_64, 1)`. Each item is decoded by `insn_decode()` using `INSN_MODE_32` or `INSN_MODE_64`, checked against `expected_length`, and then passed to `intel_pt_get_insn()` for semantic classification.

The test keeps going within a data set after individual failures by setting `ret = -1`, which allows verbose output to report multiple bad vectors. Unknown expectation strings become `-1` through `get_op()` or `get_branch()`, causing the comparison to fail.

## Dependencies

This file depends directly on Linux/perf test infrastructure headers, `arch/x86/include/asm/insn.h`, and `intel-pt-decoder/intel-pt-insn-decoder.h`. It also depends on the generated include fragments created from `insn-x86-dat-src.c`.

The exact enum values and decoder behavior come from the included x86 instruction decoder and Intel PT decoder APIs. The code assumes `MAX_INSN_SIZE` is large enough for every byte array in the generated corpus.

## Integration Points

The exported integration point is `test__insn_x86()`, which is registered through the arch test suite infrastructure included by `arch-tests.h`. The test bridges three artifacts: source corpus (`insn-x86-dat-src.c`), generated C initializers, and decoder implementation behavior.

Diagnostics use `pr_debug()`, so `perf test -v` is the intended way to inspect the instruction associated with a failure.

## Risks

The mapping functions are string tables, so adding a new expected operation or branch label to the generated data requires updating these maps. A missing mapping produces a failure that looks like a decoder mismatch.

The test is intentionally strict about instruction length and classification, but it does not compare the `asm_rep` text to decoder output in this source; that string is mostly diagnostic here. Generated-data drift, mode-specific decoding differences, and changes to Intel PT enums are the main maintenance risks.

## Test/Build Signals

Build success confirms the generated include files match `struct test_data` and that decoder headers expose the expected APIs. Runtime success means all 32-bit and 64-bit records decode, have the expected length, and receive the expected Intel PT operation, branch classification, and relative value. Verbose failure messages identify the affected assembly representation and mismatched field.
