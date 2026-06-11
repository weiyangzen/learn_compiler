# Research: sources/llvm-project/clang/lib/AST/ExprClassification.cpp

Source group: `group-004831-300a45c6427b`
Grouped report: `Docs/researches/groups/group-004831-300a45c6427b_research.md`

## `sources/llvm-project/clang/lib/AST/ExprClassification.cpp`
Implements `Expr::classify` and related lvalue/modifiability logic, mapping AST node kinds to Clang’s internal expression classification model (`LValue`, `XValue`, `PRValue`, special temporaries, member-function designators, ObjC property cases). This is semantic policy code rather than storage code.

Important symbols/configuration are `Expr::ClassifyImpl`, `ClassifyInternal`, `ClassifyDecl`, `ClassifyUnnamed`, `ClassifyMemberExpr`, `ClassifyBinaryOp`, `ClassifyConditional`, and `IsModifiable`. The file heavily consults `LangOptions`, especially `CPlusPlus`, `CPlusPlus11`, `HLSL`, `OpenCL`, because value-category rules differ by language mode. It also relies on type queries (`isReferenceType`, `isFunctionType`, `isRecordType`, `isVoidType`, etc.) and on AST node-specific APIs such as `getValueKind()`, `getCallReturnType()`, and `IgnoreParenImpCasts()`.

Integration role: downstream diagnostics and semantic checks use this classification to decide whether expressions are assignable, bindable, or otherwise valid in lvalue-required contexts (`ClassifyLValue`, `isModifiableLvalue`). Risks are semantic drift and missed `StmtClass` coverage: the giant switch must stay synchronized with newly added AST nodes, and small misclassifications can produce front-end bugs or wrong diagnostics. Study notes: the file’s structure mirrors standard wording; the easiest way to understand it is by grouping cases into always-lvalues, always-prvalues, and “forward to subexpression/type-driven” nodes.
