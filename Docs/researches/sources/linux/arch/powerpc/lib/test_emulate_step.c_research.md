# Research: sources/linux/arch/powerpc/lib/test_emulate_step.c

## Purpose
Provides a comprehensive late-init self-test harness for the instruction emulation logic in `sstep.c`. It compares emulated state transitions against the state produced by executing real instructions through a controlled assembly harness.

## Important APIs/Data Structures
Important pieces are `init_pt_regs()`, many `test_*` load/store generators, `emulate_compute_instr()`, `execute_compute_instr()`, `run_tests_load_store()`, and `run_tests_compute()`. Test metadata is carried through `compute_tests`, `MAX_SUBTESTS`, and flag bits such as `IGNORE_GPR`, `IGNORE_XER`, `IGNORE_CCR`, and `NEGATIVE_TEST`.

## Control Flow
Load/store tests build explicit instruction words and compare emulation results against expected effects. Compute tests copy one `pt_regs` image into `exp` and `got`, emulate the decoded instruction into one copy, execute the real instruction into the other via `exec_instr`, then compare GPR/LR/XER/CR with configurable ignore masks before printing PASS or FAIL.

## Dependencies
Depends on `asm/sstep.h`, opcode/inst helpers, `asm/text-patching.h`, and the assembly helper in `test_emulate_step_exec_instr.S`. CPU feature checks gate tests for optional facilities so the suite can run on varied machines.

## Integration Points
This is the direct regression net for `analyse_instr()`, `emulate_update_regs()`, and `emulate_loadstore()`. It also exercises runtime instruction patching by replacing the NOP in the assembly harness with each candidate instruction.

## Risks
The harness executes instructions inside the kernel, so wrong save/restore or unsupported feature assumptions can turn a test bug into real corruption. Negative tests only prove decoder refusal, not all architecturally undefined corner cases.

## Test/Build Signals
Strong test signal: `late_initcall(test_emulate_step)` and a boot log banner announcing instruction emulation self-tests. Build-wise it compiles into the PowerPC arch library beside the code under test.
