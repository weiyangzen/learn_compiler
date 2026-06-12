# Research: sources/linux/arch/mips/mm/uasm-mips.c

## Purpose
Provides the classic MIPS backend for the uasm micro-assembler. It defines opcode encodings, operand layouts, and relocation patching for dynamically generated MIPS instructions.

## Important APIs/data structures
- `insn_table[]` maps generic uasm opcodes to MIPS encodings, including MIPSr6 variants and cache/ll-sc differences.
- `build_bimm()` and `build_jimm()` encode word-aligned branch and jump immediates.
- `build_insn()` validates opcode availability, inserts operand fields, and writes the final word.
- `__resolve_relocs()` patches PC-relative branch relocations.
- Pulls in the shared exported helper layer from `uasm.c`.

## Control flow
The shared uasm wrappers call into `build_insn()`, which selects the instruction template, validates unsupported combinations such as `daddiu` on buggy cores, encodes each operand according to the opcode’s field mask, and emits the raw instruction word. Later relocation resolution adjusts branch immediates once label addresses are fixed.

## Dependencies
Uses architecture instruction definitions from `asm/inst.h`, ELF relocation types, CPU bug helpers, and the common uasm layer in `uasm.c`.

## Integration points
This is the default backend used by dynamic code emitters such as `tlbex.c` and the MIPS BPF JIT when they call generic `uasm_i_*` helpers.

## Risks
The opcode table must track ISA revisions and special encodings closely. A wrong field mapping or missing r6 distinction would produce valid-looking but semantically wrong generated code.

## Test/build signals
Conditional table entries for `CONFIG_CPU_MIPSR6` and CPU errata are the main build signals. Effective testing happens through any subsystem that emits runtime MIPS instructions.
