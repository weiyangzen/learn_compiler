# Research: sources/linux/arch/powerpc/lib/test_emulate_step_exec_instr.S

## Purpose
Implements the low-level execution harness used by the emulate-step self-tests. It loads a synthetic `pt_regs` image into machine state, executes one patched instruction, and writes the resulting state back for comparison.

## Important APIs/Data Structures
`exec_instr` is the sole exported entry point. Important mechanisms are the patch site `patch__exec_instr`, stack-frame save/restore macros for volatile and non-volatile registers, explicit LR/CR/XER preservation, and an exception-table fixup that converts a faulting test instruction into `-EFAULT`.

## Control Flow
The routine allocates an interrupt-style frame, saves the caller-visible non-volatile state, loads LR/CR/XER/GPRs from the supplied register image, executes the instruction patched over the aligned NOP slot, then stores the resulting architectural state back into the same `pt_regs` block before restoring the original frame and returning.

## Dependencies
Depends on `asm-offsets.h`, `asm/ppc_asm.h`, `asm/code-patching-asm.h`, and the exception-table framework.

## Integration Points
Called only from `test_emulate_step.c`, but it is the essential integration bridge that lets tests compare emulator output with real hardware execution of the same instruction encoding.

## Risks
The harness intentionally mutates machine state, so any save/restore mistake can invalidate all comparison results. It also cannot safely model every instruction class; the surrounding C code limits usage to the supported test set.

## Test/Build Signals
Build signal comes from the patch-site symbol consumed by `patch_instruction_site()` in the C tests. The `_ASM_NOKPROBE_SYMBOL` marker signals that instrumentation would be unsafe.
