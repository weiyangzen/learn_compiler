# Research: sources/linux/arch/powerpc/lib/sstep.c

## Purpose
Implements PowerPC single-step emulation for branches, barriers, integer compute, scalar/FP/vector loads and stores, atomic sequences, and a small set of privileged or feature-gated operations. It is the decoder/executor used when the kernel needs to emulate one instruction instead of letting hardware retire it directly.

## Important APIs/Data Structures
`struct instruction_op` is the central decoded instruction description; `analyse_instr()`, `emulate_update_regs()`, `emulate_loadstore()`, and `emulate_step()` are the top-level APIs. The file also carries many helpers for effective-address calculation, byte reversal, alignment handling, FPR/VMX/VSX transfer, and special helpers such as `emulate_dcbz()` and `handle_stack_update()`.

## Control Flow
`emulate_step()` first calls `analyse_instr()` to classify the opcode and fill `instruction_op`. Pure register/control-flow cases are applied by `emulate_update_regs()`, while memory operations go through `emulate_loadstore()`, which branches again across atomic, scalar, FP, VMX, VSX, and multiword cases before optionally updating the base register for update-form instructions.

## Dependencies
Depends on kernel uaccess helpers, `pt_regs`, CPU feature tables, instruction decode macros from `asm/disassemble.h` and `asm/sstep.h`, and external assembly helpers such as `get_fpr()`, `put_fpr()`, `do_lq()`, `do_stq()`, `load_vsrn()`, and `store_vsrn()`. Feature blocks are compiled conditionally for FPU, Altivec, VSX, 32-bit, and 64-bit paths.

## Integration Points
Called by PowerPC exception and tracing paths that need architectural instruction emulation. Its behavior is validated by `test_emulate_step.c`, and its no-probe annotations matter because kprobes and fault handling can recurse badly if this decoder is instrumented.

## Risks
The file is large and table-free, so decoder drift is a real maintenance risk when ISA support expands. Cross-endian loads/stores, misalignment handling, and feature-gated FPU/VMX/VSX state access are subtle, and silent no-op returns for unavailable live register state in kernel mode can hide mistakes if callers assume full emulation happened.

## Test/Build Signals
There is no file-local build rule here, but it is part of the PowerPC arch library build. `test_emulate_step.c` is the direct self-test signal for behavior, and the many `NOKPROBE_SYMBOL` markers are a build-time signal that instrumentation safety is part of the design.
