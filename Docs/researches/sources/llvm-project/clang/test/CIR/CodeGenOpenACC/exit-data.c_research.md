# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/exit-data.c

Source group: `group-005082-4ddadef971d8`
Grouped report: `Docs/researches/groups/group-005082-4ddadef971d8_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/exit-data.c`
- Purpose: covers unstructured `#pragma acc exit data` lowering for `copyout`, `delete`, and `detach`, including `async`, `if`, `wait`, `devnum`, and `finalize`.
- Important symbols/configuration: each case starts with `acc.getdeviceptr`, then emits `acc.exit_data`, then the clause-specific terminal op `acc.copyout`, `acc.delete`, or `acc.detach`; `structured = false` is preserved throughout.
- Dependencies/integration: mirrors enter-data semantics but adds clause-specific `dataClause` tagging on `acc.getdeviceptr`, plus propagation of `async`, `wait`, and `finalize` onto both the region-level op and the follow-up data action.
- Risks/study notes: the important ABI/lowering invariant is that the device pointer lookup and the actual exit action stay synchronized; regressions would show up as mismatched modifiers, missing `finalize`, or wrong sequencing between `acc.exit_data` and the trailing clause op.
