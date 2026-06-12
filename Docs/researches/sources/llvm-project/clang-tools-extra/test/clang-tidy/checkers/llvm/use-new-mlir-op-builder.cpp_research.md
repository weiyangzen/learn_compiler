# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/llvm/use-new-mlir-op-builder.cpp

## Purpose
This regression test validates llvm-use-new-mlir-op-builder rewrites from builder.create<Op>(...) to Op::create(builder, ...) for MLIR-like operations.

## Important APIs/Data Structures
- Checker under test: `llvm-use-new-mlir-op-builder`.
- Top-level execution is defined by file-local `RUN` comments.
- Namespaces modeled: `mlir`.
- Types modeled: `Location`, `Value`, `OpBuilder`, `ImplicitLocOpBuilder`, `ModuleOp`, `NamedOp`, `OperandOp`, `CustomBuilder`.
- Macros modeled: `ASSIGN`.
- Callable declarations/examples include: `create`, `OpTy`, `getUnknownLoc`, `ModuleOp`, `NamedOp`, `getResult`, `OperandOp`, `g`, `f`.
- Expected diagnostics are encoded with 12 `CHECK-MESSAGES` marker(s).
- Expected fixes are encoded with 13 `CHECK-FIXES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: :[[@LINE+2]]:3: warning: use 'OpType::create(builder, ...)' instead of 'builder.create<OpType>(...)' [llvm-use-new-mlir-op-builder]`
- `CHECK-FIXES: T::create(b, b.getUnknownLoc(), "gaz");`
- `CHECK-MESSAGES: :[[@LINE+2]]:12: warning: use 'OpType::create(builder, ...)'`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `llvm-use-new-mlir-op-builder`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.
- Fix-it integration is checked by matching rewritten output against `CHECK-FIXES` patterns.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Fix checks are whitespace- and token-sensitive, especially around qualifiers, namespaces, macros, and comments.
- Macro examples cover source-location behavior; simplifying them can remove important coverage.
- Template cases can vary with language mode and delayed-template-parsing settings.
- Namespace spelling, nesting, attributes, and closing comments are part of the expected behavior.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy %s llvm-use-new-mlir-op-builder %t`.
- FileCheck signal includes 12 diagnostic marker(s), 13 fix marker(s).
- Local size signal: 118 source line(s).
