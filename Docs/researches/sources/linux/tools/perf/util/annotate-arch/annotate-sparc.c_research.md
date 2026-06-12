# Research: sources/linux/tools/perf/util/annotate-arch/annotate-sparc.c

## Purpose
This file registers SPARC-specific instruction operation classification for perf annotate. It recognizes SPARC calls, returns, moves, integer branches, register branches, floating-point branches, and `cw`/`cx` prefixed forms.

## Important APIs/data structures
`arch__new_sparc()` initializes the SPARC `struct arch`. `sparc__associate_instruction_ops()` maps mnemonics to generic `call_ops`, `ret_ops`, `mov_ops`, or `jump_ops`. Helper predicates `is_branch_cond()`, `is_branch_reg_cond()`, and `is_branch_float_cond()` encode accepted condition suffixes.

## Control flow
The association callback first handles exact `call`, `jmp`, and `jmpl` as calls; `ret`, `retl`, and `return` as returns; and `mov` as moves. For other mnemonics it strips `cw`/`cx` prefixes, tests `b...` integer/register branch suffixes, and tests `fb...` floating-point branch suffixes. Matched operations are cached with `arch__associate_ins_ops()`.

## Dependencies
The implementation uses `../../util/disasm.h` for operation tables and architecture definitions, along with `zalloc()` and string helpers.

## Integration points
The operation classifications are consumed by common annotation rendering, jump target marking, call/return display, and operand parsing. Setting `arch->objdump.comment_char = '#'` aligns shared parsers with SPARC objdump output.

## Risks
The condition recognition is manually enumerated and may miss newer aliases or architecture extensions. `jmp` and `jmpl` are treated as calls rather than generic jumps because they can be call-like on SPARC, but this can overstate call semantics for pure indirect jumps. No custom operand parser resolves branch targets.

## Test/build signals
Compile perf with SPARC architecture support. Runtime checks should cover exact call/return/move names, integer branches such as `be`, register branches such as `brz`, floating branches such as `fbne`, prefixed forms, and invalid branch-looking mnemonics.
