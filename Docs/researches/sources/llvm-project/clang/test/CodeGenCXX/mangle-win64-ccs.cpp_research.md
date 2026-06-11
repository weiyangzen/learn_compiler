# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-win64-ccs.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-win64-ccs.cpp`
Purpose: contrasts Win64 and Linux Itanium handling of `sysv_abi` and `ms_abi` in function-pointer types. `func_as_int` and `useThem()` show that only the non-default ABI gets encoded on each target. Integration role: documents that calling-convention mangling is target-default-sensitive, not purely attribute-sensitive. Risk: same source produces intentionally different names across host ABIs.
