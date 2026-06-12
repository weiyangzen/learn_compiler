# Research: sources/llvm-project/lldb/test/API/linux/aarch64/sme_only_registers/main.c

## Purpose
Inferior or fixture source for AArch64 Scalable Matrix Extension register support. It creates the target-side symbols, state, memory layout, registers, crash, or bundle contents consumed by the corresponding LLDB API test.

## Important APIs/Data Structures
File size: 500 lines. C/C++/assembly-visible functions: gpr_only_memcmp, check_register_values, write_fp_control, write_sve_regs, write_sme_regs, write_simd_regs, expr_function, get_initial_state, main macros/constants: PR_SME_SET_VL, PR_SME_GET_VL, SM_INST, SMSTART, SMSTART_SM, SMSTART_ZA, SMSTOP, SMSTOP_SM, SMSTOP_ZA, HWCAP2_SME2, VREG_NUM, VREG_SIZE, VERIFY_V, VERIFY_P, VERIFY_Z, MAX_VL_BYTES.

## Control Flow
Runtime starts at `main` when present, initializes the fixture state, and either stops at source markers, calls helper functions, triggers a signal/crash, loads a library, or exits with a known value. Key functions in flow: gpr_only_memcmp, check_register_values, write_fp_control, write_sve_regs, write_sme_regs, write_simd_regs, expr_function, get_initial_state. Notable source markers/comments: include <asm/hwcap.h>, include <stdbool.h>, include <stdint.h>, include <stdio.h>, include <stdlib.h>, include <string.h>.

## Dependencies
C/C++ includes: asm/hwcap.h, stdbool.h, stdint.h, stdio.h, stdlib.h, string.h, sys/auxv.h, sys/prctl.h; LLDB Python/SB API or command interpreter; Linux platform behavior; AArch64 target support; SME/SME2 capable kernel/compiler.

## Integration Points
Same-directory listed companions: Makefile, TestSMEOnlyRegisters.py. It provides symbols, source markers, register/memory state, packaging inputs, or generated artifacts that the associated test driver consumes.

## Risks
exact LLDB command output and diagnostic text are asserted; inline/handwritten assembly is sensitive to assembler, architecture, and optimization details.

## Test/Build Signals
compilation/link success through the local Makefile; normal exit status 0 is expected unless the test intentionally stops or crashes earlier; intentional signal/crash behavior is part of validation.
