# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-device_type-ast.cpp

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-device_type-ast.cpp`
Purpose: AST regression test for `device_type`/`dtype` on compute constructs, including PCH replay. `NormalUses` and `TemplUses` check canonical AST rendering for identifiers like `default`, `nvidia`, `radeon`, `host`, `multicore`, `acc_device_nvidia`, and `*`; `FileCheck` also verifies instantiated template output. Integration role: proves device-type clause information is retained as structured AST, not just diagnostics. Risk: enum/string spelling in dumps is brittle and tied to pretty-printer behavior.
