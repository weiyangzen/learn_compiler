# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/ReplaceAutoPtrCheck.cpp

## Purpose
Implements `modernize-replace-auto-ptr`, replacing `std::auto_ptr` spelling with `std::unique_ptr` and making ownership transfers explicit with `std::move`.

## Important APIs/Data Structures
Uses matchers for `TypeLoc`, `UsingDecl`, `CXXOperatorCallExpr`, `CXXConstructExpr`, and a custom `isLValue` matcher. `utils::IncludeInserter` adds `<utility>` for move fixes.

## Control Flow
Matchers bind type spellings and `using std::auto_ptr`, then separately bind lvalue `auto_ptr` arguments used in assignment or one-argument construction. `check` wraps ownership-transfer expressions in `std::move(...)` and inserts `<utility>`. For type spelling, it locates only the `auto_ptr` token, handles macro spelling locations, verifies token text, and replaces it with `unique_ptr`.

## Dependencies
Depends on AST context/matchers, lexer source ranges, preprocessor callbacks, and include insertion.

## Integration Points
Registered as `modernize-replace-auto-ptr`. Option `IncludeStyle` controls include placement.

## Risks
The token-text check avoids rewriting aliases but can suppress fixes for unusual spelling. Ownership transfer matching assumes `std::auto_ptr` copy construction and assignment semantics. Macro spelling is handled carefully but still limited.

## Test/Build Signals
Tests should cover variable types, typedefs, parameters/returns, using declarations, assignment, copy construction, aliases, macro locations, and `<utility>` insertion.
