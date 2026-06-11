# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-construct-gang-ast.cpp

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-construct-gang-ast.cpp`
AST-dump regression for `#pragma acc loop gang` parsing/semantic lowering, run both directly and through PCH (`-emit-pch` / `-include-pch`) with `FileCheck`. `NormalUses` exercises orphaned loops and loops under `kernels`, `parallel`, and `serial`, covering `gang(dim:1)`, `gang(static:Val)`, duplicated `gang(...)` clauses, combined `dim/static`, bare `gang`, and `static:*` represented as `OpenACCAsteriskSizeExpr`. `TemplateUses<T, One>` adds dependent expressions, then verifies instantiation rewrites via `SubstNonTypeTemplateParmExpr`, `ConstantExpr`, and lvalue-to-rvalue conversions; integration-wise this protects the OpenACC AST node shape and parent linkage, with risk concentrated in template substitution, PCH serialization, and clause argument classification.
