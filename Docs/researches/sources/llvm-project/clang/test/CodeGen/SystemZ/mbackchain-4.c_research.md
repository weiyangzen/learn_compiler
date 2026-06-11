# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/mbackchain-4.c

Source group: `group-005719-a6720cbf085b`
Grouped report: `Docs/researches/groups/group-005719-a6720cbf085b_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/mbackchain-4.c`
- Purpose: assembly-level test for function-level `target("backchain")` attribute affecting return-address access codegen.
- Important symbols: `foo` returns `__builtin_return_address(1)`.
- Configuration: requires registered SystemZ target, compiles with `-O1` to asm.
- Dependencies: SystemZ frame layout knowledge and backend expansion of `__builtin_return_address`.
- Integration role: proves per-function target attributes influence prologue/frame expectations, not just IR metadata.
- Risks: highly ABI/layout-specific; stack slot offset `112(%r1)` is exact and may change if backend frame conventions evolve.
- Study notes: complements the IR attribute tests by checking an observable behavioral consequence.
