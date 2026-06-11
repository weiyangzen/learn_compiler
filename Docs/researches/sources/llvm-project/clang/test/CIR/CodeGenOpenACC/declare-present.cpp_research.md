# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-present.cpp

Source group: `group-005082-4ddadef971d8`
Grouped report: `Docs/researches/groups/group-005082-4ddadef971d8_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/declare-present.cpp`
- Purpose: verifies `#pragma acc declare present` lowering for parameters, locals, pointers, and array sections in member and free functions.
- Important symbols/configuration: uses `acc.present` instead of `acc.declare_device_resident`; cleanup still goes through `acc.declare_enter`, `acc.declare_exit`, and `acc.delete`, but with `dataClause = #acc<data_clause acc_present>`.
- Dependencies/integration: tied to CIR stack allocation and cleanup emission, including nested cleanup scopes for split `declare present` blocks and correct bound lowering for `[1:1]`.
- Risks/study notes: main failure modes are wrong clause tagging on `acc.delete`, incorrect nesting of cleanup regions, and mismatches between parameter/local allocas and the ACC operands produced from them.
