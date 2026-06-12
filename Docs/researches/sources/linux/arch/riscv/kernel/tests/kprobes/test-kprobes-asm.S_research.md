# Research: sources/linux/arch/riscv/kernel/tests/kprobes/test-kprobes-asm.S

## Purpose
This file provides RISC-V self-test support in `sources/linux/arch/riscv/kernel/tests/kprobes/test-kprobes-asm.S`. #include <linux/linkage.h> #include <asm/asm.h> #include "test-kprobes.h" SYM_FUNC_START(test_kprobes_add) li a1, KPROBE_TEST_MAGIC_UPPER li a2, KPROBE_TEST_MAGIC_LOWER test_kprobes_add_addr1:

## Important APIs/Data Structures
Assembly or script entry labels include `test_kprobes_add_addr1`, `test_kprobes_add_addr2`, `test_kprobes_jal_addr1`, `test_kprobes_jal_addr2`, `test_kprobes_jalr_addr`, `test_kprobes_auipc_addr`, `test_kprobes_branch_addr1`, `test_kprobes_branch_addr2`.

## Control Flow
Execution is label-driven, with entry points such as `test_kprobes_add_addr1`, `test_kprobes_add_addr2`, `test_kprobes_jal_addr1`, `test_kprobes_jal_addr2`, `test_kprobes_jalr_addr` steering the linear instruction sequences. The terminating path returns control directly to a caller, trap exit, or firmware interface after restoring the required state.

## Dependencies
Primary headers: `<linux/linkage.h>`, `<asm/asm.h>`, `"test-kprobes.h"`.

## Integration Points
Integration is mainly through the local arch test harness: Kconfig selects the test, the sibling Makefile links it, and helper sources provide the exercised code paths.

## Risks
The code manipulates live task or register context, so ABI mistakes can break exception return, clone/exec setup, or signal delivery. Instrumentation paths are concurrency-sensitive and depend on exact instruction decoding, slot preparation, and synchronization. Assembly and linker-visible symbol drift is high risk because register-save conventions and section layouts must stay in exact sync with the C side.

## Test/Build Signals
This file participates in explicit self-test coverage, so Kconfig selection and the sibling arch test Makefiles are the clearest build/execution signals.
