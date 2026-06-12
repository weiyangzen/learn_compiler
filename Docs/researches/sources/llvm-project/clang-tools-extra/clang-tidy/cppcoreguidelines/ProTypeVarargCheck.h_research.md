# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/ProTypeVarargCheck.h

## Purpose
Provides implementation for `ProTypeVarargCheck` in the C++ Core Guidelines clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `ProTypeVarargCheck`; language gate: C++.

## Control Flow
Clang-tidy calls `registerPPCallbacks`, `registerMatchers`, `check` during the check lifecycle; preprocessor callbacks supplement or replace AST matching.

## Dependencies
includes `"../ClangTidyCheck.h"`; namespace context `clang::tidy::cppcoreguidelines`; source-manager/lexer APIs; preprocessor callbacks.

## Integration Points
Included by the paired `.cpp` implementation and by module registration code; its class declaration is the factory construction contract.

## Risks
matcher scope must balance guideline coverage against noisy diagnostics on intentional low-level code.

## Test/Build Signals
successful compilation in the `cppcoreguidelines` clang-tidy module; preprocessor callback tests using macro/comment input; language-mode gating checks.
