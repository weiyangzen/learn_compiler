# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/MoveForwardingReferenceCheck.cpp

## Purpose
Implements detection of forwarding-reference parameters passed to `std::move`, where `std::forward<T>` is usually required to preserve value category.

## Important APIs/Data Structures
Defines `refersToEnclosingVariableOrCapture` to handle lambda captures and local references. The matcher binds `call-move`, `parm-var`, `type-parm-decl`, and optional unqualified lookup data as `lookup`. Fix-it generation uses `Lexer::makeFileCharRange`.

## Control Flow
`registerMatchers` finds `std::move` calls whose argument is a forwarding-reference parameter tied to a template type parameter. `check` diagnoses the call and tries to replace `move` with an appropriate `forward<T>` spelling, respecting qualified/unqualified calls and available lookup information.

## Dependencies
Depends on the local header and `Lexer`. It uses AST matchers, `DeclRefExpr`, `ParmVarDecl`, `TemplateTypeParmDecl`, and source ranges.

## Integration Points
Integrated as a C++11-or-later AST check with fix-its. It interacts with namespace qualification and using-declaration lookup to decide whether to suggest `forward`, `std::forward`, or avoid a fix.

## Risks
Fix-it safety depends on the visible lookup context for `forward`; unqualified `move` with unknown `forward` availability is intentionally cautious. Captures and forwarding references through wrappers can be missed.

## Test/Build Signals
Tests should cover qualified and unqualified `move`, existing `using std::forward`, lambda captures, non-forwarding rvalue references, const references, templates, and fix-it text. Build signals include source-range creation through `Lexer::makeFileCharRange`.
