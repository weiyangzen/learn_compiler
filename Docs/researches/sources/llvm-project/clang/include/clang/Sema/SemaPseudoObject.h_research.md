# Research: sources/llvm-project/clang/include/clang/Sema/SemaPseudoObject.h

Source group: `group-004812-6b312b24d08c`
Grouped report: `Docs/researches/groups/group-004812-6b312b24d08c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaPseudoObject.h`
Defines the semantic entry points for pseudo-object expressions, which are AST forms whose syntactic source does not map 1:1 to evaluation semantics. The API is intentionally narrow: `checkIncDec`, `checkAssignment`, `checkRValue`, and `recreateSyntacticForm`, all operating on `PseudoObjectExpr`-related flows. Dependencies are expression/operator enums plus `SemaBase`; integration is as a specialized sub-sema used when assignments, increments, or rvalue conversion touch pseudo-objects such as property-like constructs. Risk is split representation: semantic lowering and syntactic reconstruction must remain consistent for diagnostics, codegen, and serialization.
