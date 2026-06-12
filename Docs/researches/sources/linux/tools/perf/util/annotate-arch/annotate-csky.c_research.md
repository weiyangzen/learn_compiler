# Research: sources/linux/tools/perf/util/annotate-arch/annotate-csky.c

## Purpose
This file registers C-SKY-specific instruction classification for perf annotate. It lets the generic disassembly layer recognize C-SKY branches, calls, and returns so jump arrows, call formatting, and control-flow aware annotation can work on C-SKY perf data.

## Important APIs/data structures
`arch__new_csky()` allocates and initializes a `struct arch` with name, ELF machine flags, objdump comment syntax, and the instruction association callback. `csky__associate_ins_ops()` maps mnemonic strings to the generic `jump_ops`, `call_ops`, and `ret_ops` tables declared by the shared disassembly/annotation code.

## Control flow
Architecture construction calls `zalloc()`, fills `arch->name`, copies `id`, sets `arch->objdump.comment_char` to `/`, and installs `csky__associate_ins_ops`. During disassembly, unknown C-SKY mnemonics are passed to that callback; it checks explicit branch, call, and return mnemonic lists, then caches the resolved operation with `arch__associate_ins_ops()`.

## Dependencies
The implementation depends on `../disasm.h` for `struct arch`, instruction operation objects, and `arch__associate_ins_ops()`. It uses libc string comparisons, `linux/compiler.h` for `__maybe_unused`, and `linux/zalloc.h` for allocation.

## Integration points
The file plugs into perf's architecture registry through `arch__new_csky()`. Its operation choices feed shared code such as jump rendering, call/return detection, local jump target marking, and annotation control-flow analysis.

## Risks
The mnemonic list is hand-maintained and exact-match based, so newly added C-SKY branch or call aliases will be treated as ordinary instructions until added. The callback uses independent `if` blocks rather than `else if`; current mnemonic sets do not overlap, but future overlap would let later checks override earlier classification. The comment character differs from many other architectures and must match objdump output.

## Test/build signals
Build coverage comes from compiling perf with C-SKY annotate support. Runtime signals are annotated C-SKY disassembly showing recognized jump arrows, calls, and returns. Focused tests should include listed branch mnemonics, `bsr/jsri/jsr`, `rts`, and an unknown mnemonic that must remain unclassified.
