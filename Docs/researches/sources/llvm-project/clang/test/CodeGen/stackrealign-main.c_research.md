# Research: sources/llvm-project/clang/test/CodeGen/stackrealign-main.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/stackrealign-main.c`
Purpose: verifies that custom stack alignment affects `main` differently from ordinary functions. With `-mstack-alignment=64`, `main` gets `"stackrealign"` and module flag `override-stack-alignment = 64`, while `other` does not; default mode must not emit that metadata. Risk is entry-point-specific realignment logic bleeding onto non-entry functions.
