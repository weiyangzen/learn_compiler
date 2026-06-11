# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-spacemit-a100.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/riscv-spacemit-a100.c`
Purpose: validates a very broad `spacemit-a100` profile. Important rows combine scalar/vector crypto (`zbc`, `zbkc`, `zvbc`, `zvk*`), privilege/virtual-memory features (`sm*`, `ss*`, `sv*`), and wide `zvl*` vector lengths, all reflected in the ISA string. Integration role: strong coverage for vendor CPU defaults that combine user, supervisor, and machine-level architectural pieces. Risk/study note: useful for studying how Clang prints non-base privilege extensions alongside ISA features.
