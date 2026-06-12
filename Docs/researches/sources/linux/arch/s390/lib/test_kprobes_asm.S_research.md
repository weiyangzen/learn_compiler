# Research: sources/linux/arch/s390/lib/test_kprobes_asm.S

## Purpose
This assembly file provides probe target functions and companion offset symbols used by the s390 kprobe sanity tests to validate invalid-offset handling.

## Important APIs/Data Structures
The macros `KPROBES_TARGET_START` and `KPROBES_TARGET_END` define functions and emit a `name_offs` symbol as `1b - name`, capturing the offset of a marked instruction byte/word. The targets include `kprobes_target_in_insn4`, `kprobes_target_in_insn6_lo`, `kprobes_target_in_insn6_hi`, `kprobes_target_bp`, and `kprobes_target_odd`.

## Control Flow
Each target is a tiny function with a specially placed label `1:` inside or at an odd byte position relative to an instruction. The C test suite uses the generated offset symbols to ask kprobes to place probes at those positions.

## Dependencies
It depends on s390 linkage macros and `FTRACE_GEN_NOP_ASM` so the functions match normal probeable function layout expectations.

## Integration Points
This is the fixture side of the interface declared in `test_kprobes.h` and consumed by `test_kprobes.c`.

## Risks
Because the test logic assumes exact instruction layout, any macro or assembler change that alters emitted bytes could invalidate the intended offsets and silently weaken the test’s meaning.

## Test/Build Signals
Successful assembly and correct KUnit expectations in `test_kprobes.c` are the direct validation signals.
