# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/enter-data.c

Source group: `group-005082-4ddadef971d8`
Grouped report: `Docs/researches/groups/group-005082-4ddadef971d8_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/enter-data.c`
- Purpose: exercises unstructured `#pragma acc enter data` lowering across `copyin`, `create`, and `attach`, including modifier, `async`, `if`, and `wait` variants.
- Important symbols/configuration: checks `acc.copyin`, `acc.create`, `acc.attach`, followed by `acc.enter_data`; all clause ops carry `structured = false`, with modifiers such as `readonly`, `alwaysin`, and `zero`.
- Dependencies/integration: depends on CIR loads/casts to produce `si32` and boolean-compatible operands for `async(parmVar)`, `if (parmVar == 1)`, and `wait(devnum: ...)`; this is a direct parser-to-dialect coverage file.
- Risks/study notes: clause ordering is deliberately permuted (`async` before/after data clauses, `wait` with queue lists/devnum), so this is sensitive to canonicalization changes and to keeping clause operands consistent between clause op and enclosing `acc.enter_data`.
