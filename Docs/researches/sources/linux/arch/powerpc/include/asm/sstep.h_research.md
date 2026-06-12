# Research: sources/linux/arch/powerpc/include/asm/sstep.h

## Purpose
Instruction classification and single-step emulation helpers for ptrace, probes, and trap handling on PowerPC. The header comment frames it as We don't allow single-stepping an mtmsrd that would clear MSR_RI, since that would make the exception unrecoverable Since we need to single-step to proceed from a breakpoint,.

## Important APIs/Data Structures
Key callable entry points include `analyse_instr`, `emulate_update_regs`, `emulated`, `emulate_loadstore`, `emulate_dcbz`. Important data structures or enums include `pt_regs`, `instruction_op`, `vsx_reg`, `instruction_type`. Important compile-time constants/macros include `IS_MTMSRD`, `IS_RFID`, `INSTR_TYPE_MASK`, `OP_IS_LOAD`, `OP_IS_STORE`, `OP_IS_LOAD_STORE`, `SETREG`, `SETCC`. Its direct include surface ties it to `asm/inst.h`.

## Control Flow
This header is mostly declarative, so control flow lives in its consumers. They include the file, call helpers such as `analyse_instr`, `emulate_update_regs`, `emulated`, `emulate_loadstore`, `emulate_dcbz`, and use the macros and layouts here to decide the next low-level architecture step.

## Dependencies
Direct include dependencies are `asm/inst.h`.

## Integration Points
The visible integration points are the out-of-line helpers declared here, especially `analyse_instr`, `emulate_update_regs`, `emulated`, `emulate_loadstore`, `emulate_dcbz`, plus the subsystems that include this header for constants or layout definitions.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `analyse_instr`, `emulate_update_regs`, `emulated`, `emulate_loadstore`.
