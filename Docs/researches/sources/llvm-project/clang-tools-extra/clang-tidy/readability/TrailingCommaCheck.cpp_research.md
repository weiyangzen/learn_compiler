# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/TrailingCommaCheck.cpp

## Purpose
Implements policy-based enforcement of trailing comma presence or absence in enum definitions and initializer lists.

## Important APIs/Data Structures
Defines `OptionEnumMapping` for `CommaPolicyKind` values `Append`, `Remove`, and `Ignore`. Helpers include `isSingleLine`, matchers `isMacro`, `isEmptyEnum`, and `isEmptyInitList`, plus methods `checkEnumDecl`, `checkInitListExpr`, and `emitDiag`.

## Control Flow
The constructor reads single-line and multi-line policies and emits a configuration diagnostic if both ignore. `registerMatchers` binds non-empty, non-macro enum definitions and init lists. `check` dispatches by binding. Each checker chooses policy based on source line span, locates the last relevant token or next token after the last initializer, skips unsupported macro-like token situations and pack expansions, and `emitDiag` inserts or removes a comma.

## Dependencies
Uses AST context/matchers, local lexer utilities, clang lexer, option enum mapping, token APIs, and diagnostics.

## Integration Points
Registered as `readability-trailing-comma`; header declares policies and helper methods.

## Risks
Macro-origin lists and suspicious next tokens are skipped. Pack expansions are skipped. Line-number based single/multi-line classification uses expansion locations, which can matter with macros.

## Test/Build Signals
Tests should cover append/remove/ignore policies, single-line and multi-line enums/init lists, empty lists, macros, pack expansions, existing comma, missing comma, and configuration diagnostics.
