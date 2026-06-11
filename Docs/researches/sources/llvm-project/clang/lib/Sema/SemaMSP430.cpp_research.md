# Research: sources/llvm-project/clang/lib/Sema/SemaMSP430.cpp

Source group: `group-004975-f595e0e5772e`
Grouped report: `Docs/researches/groups/group-004975-f595e0e5772e_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaMSP430.cpp`
- Purpose: MSP430-specific semantic handling for the `interrupt` attribute.
- Important symbols: `handleInterruptAttr` requires a function/method subject, no parameters, `void` return type, exactly one integer-constant argument, and bounds-checks the vector number to `0..63`; on success it adds `MSP430InterruptAttr` and implicit `UsedAttr`.
- Dependencies/configuration: uses generic Sema attribute helpers (`checkExactlyNumArgs`, `getIntegerConstantExpr`), AST allocation via `ASTContext`, and Sema diagnostics for wrong subject/type/range.
- Integration role: converts parsed MSP430 ISR annotations into validated AST attributes and marks handlers as used so later stages do not discard them.
- Risks/study notes: the file banner comment incorrectly says NVPTX, a small maintenance smell; behavior is intentionally narrow and attribute-only, so any target builtin semantics for MSP430 must live elsewhere.
