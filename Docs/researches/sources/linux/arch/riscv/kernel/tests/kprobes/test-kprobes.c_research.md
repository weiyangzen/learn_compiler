# Research: sources/linux/arch/riscv/kernel/tests/kprobes/test-kprobes.c

## Purpose
This file provides RISC-V self-test support in `sources/linux/arch/riscv/kernel/tests/kprobes/test-kprobes.c`, centered on `kprobe_dummy_handler` and the related helpers in the same translation unit.

## Important APIs/Data Structures
Top-level routines include `kprobe_dummy_handler`, `test_kprobe_riscv`. Important type declarations include `struct kprobe *kp;`.

## Control Flow
Top-level flow is organized around `kprobe_dummy_handler`, `test_kprobe_riscv`, with the remaining helpers covering subordinate paths and validation steps.

## Dependencies
Primary headers: `<linux/kernel.h>`, `<linux/kprobes.h>`, `<kunit/test.h>`, `"test-kprobes.h"`.

## Integration Points
Registration or externally visible hooks include `KUNIT_EXPECT_EQ(test, 0, register_kprobe(&kp[i]));`; `unregister_kprobe(&kp[i]);`; `kunit_test_suites(&kprobes_test_suite);`.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Instrumentation paths are concurrency-sensitive and depend on exact instruction decoding, slot preparation, and synchronization.

## Test/Build Signals
This file participates in explicit self-test coverage, so Kconfig selection and the sibling arch test Makefiles are the clearest build/execution signals. Runtime exposure is visible through hooks such as `kunit_test_suites(&kprobes_test_suite);`.
