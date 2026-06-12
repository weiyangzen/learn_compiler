# Research: sources/linux/arch/microblaze/include/asm/ftrace.h

## Purpose
This header defines architecture-facing constants, declarations, or inline helpers for `sources/linux/arch/microblaze/include/asm/ftrace.h`. It acts as a contract consumed by C or assembly code in the same architecture area.

## Important APIs/Data Structures
Primary declared types: dyn_arch_ftrace. Declared entry points/helpers: _mcount, ftrace_call_graph, prepare_ftrace_return, ftrace_call_adjust. Macro surface: _ASM_MICROBLAZE_FTRACE, MCOUNT_ADDR, MCOUNT_INSN_SIZE.

## Control Flow
There is no runtime flow local to a header; instead it feeds call sites with declarations such as _mcount, ftrace_call_graph, prepare_ftrace_return, ftrace_call_adjust. Compile-time flow is shaped by macros like _ASM_MICROBLAZE_FTRACE, MCOUNT_ADDR, MCOUNT_INSN_SIZE, which alter inlining, constants, or generated assembly interfaces.

## Dependencies
Externally provided symbols referenced here: extern void _mcount(void), extern void ftrace_call_graph(void). Downstream dependencies are the architecture C and assembly units that include this header and rely on its constants or declarations remaining synchronized.

## Integration Points
Its visible integration points are the declarations that other units consume, notably _mcount, ftrace_call_graph, prepare_ftrace_return, ftrace_call_adjust.

## Risks
Header-level drift is easy to miss because breakage often appears in distant consumers; declarations, macros, and generated-offset assumptions must stay synchronized with assembly and C users.

## Test/Build Signals
This header is validated indirectly by successful compilation of its consumers. There are no local tests in the file; breakage usually appears as compile failures, assembler offset mismatches, or runtime faults in architecture code using these definitions.
