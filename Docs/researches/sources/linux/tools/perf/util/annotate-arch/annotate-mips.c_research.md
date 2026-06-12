# Research: sources/linux/tools/perf/util/annotate-arch/annotate-mips.c

## Purpose
This file registers MIPS instruction classification for perf annotate. It identifies MIPS call-like branch/jump forms, returns, and generic jumps so the common annotation UI can render control flow correctly.

## Important APIs/data structures
`arch__new_mips()` creates a `struct arch` named `mips`, with objdump comment character `#`. `mips__associate_ins_ops()` maps mnemonic prefixes to the generic `call_ops`, `ret_ops`, and `jump_ops`.

## Control flow
The association callback first checks call-like prefixes such as `bal`, `bgezal`, `jal`, and related compact or likely branch forms. It then classifies `jr` as return, any other mnemonic beginning with `j` or `b` as jump, and all others as unsupported. Matched operations are cached with `arch__associate_ins_ops()`.

## Dependencies
The implementation depends on `../disasm.h` for architecture and instruction operation types, and on libc string-prefix helpers. Allocation uses `zalloc()`.

## Integration points
This callback is called by the disassembler/annotation machinery whenever MIPS instructions need operation semantics. The result feeds call/return checks, jump source counts, local jump arrows, and basic control-flow annotation.

## Risks
The classification is prefix-based, which is intentionally broad for MIPS control instructions but can misclassify unrelated future mnemonics that share a prefix. It does not parse targets itself, relying on generic operand parsing. Delay-slot semantics are not modeled here.

## Test/build signals
Perf build coverage confirms the architecture constructor compiles. Runtime validation should annotate MIPS samples containing `jal`, `jr`, conditional branches, and non-control instructions, confirming call/return/jump classification and absence of false positives for ordinary instructions.
