# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/ClangDiagnostic.h

## Purpose

`ClangDiagnostic.h` defines LLDB's Clang-specific diagnostic wrapper. It stores diagnostic metadata in the generic `Diagnostic` framework while preserving Clang `FixItHint` objects for later expression rewriting.

## Important APIs and Data Structures

- `ClangDiagnostic` derives from `Diagnostic` with origin `eDiagnosticOriginClang`.
- `FixItList` is a `std::vector<clang::FixItHint>`.
- `classof` methods support LLVM-style RTTI from `Diagnostic`.
- `HasFixIts`, `AddFixitHint`, and `FixIts` expose collected Clang fix-its.
- The constructor accepts `DiagnosticDetail` and a Clang compiler diagnostic ID.

## Control flow

`ClangExpressionParser`'s diagnostic adapter creates `ClangDiagnostic` instances when Clang emits diagnostics. Error diagnostics receive direct fix-its; related note fix-its can be attached to the previous error if it has no fix-its. Later, `ClangExpressionParser::RewriteExpression` scans diagnostics, downcasts to `ClangDiagnostic`, and applies the stored `FixItHint` objects to Clang's edit machinery.

## Dependencies

The header depends on Clang `Diagnostic` and `FixItHint` definitions plus LLDB `DiagnosticManager`, diagnostic origin/severity definitions, and basic LLDB types.

## Integration points

`ClangDiagnosticManagerAdapter` populates this type. `DiagnosticManager` stores it through the base `Diagnostic` interface. `RewriteExpression` relies on `FixIts()` retaining Clang source ranges and replacement text until rewrite time.

## Risks

The stored fix-its remain valid only relative to the `SourceManager` and source buffers used by the parser. Warning fix-its are intentionally not retained by the adapter, so callers should not expect all Clang fix-its to be available. Any change to diagnostic origin values or LLVM RTTI behavior can break downcasting in rewrite code.

## Test/Build Signals

Build signals include Clang `FixItHint` ABI/API compatibility and successful LLVM RTTI casts. Runtime signals include expression diagnostics with source locations, fix-it retention on errors, and successful `expression --top-level` or regular expression rewrite attempts that set a fixed expression in `DiagnosticManager`.
