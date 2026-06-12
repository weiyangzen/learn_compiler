# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/MakeSmartPtrCheck.h

## Purpose
Declares the abstract base class used by smart-pointer make-function modernization checks.

## Important APIs/data structures
`MakeSmartPtrCheck` derives from `ClangTidyCheck`. It defines `SmartPtrTypeMatcher`, pure virtual `getSmartPointerTypeMatcher`, static binding name `PointerType`, and private helpers `checkConstruct`, `checkReset`, `replaceNew`, and `insertHeader`.

## Control flow
Subclasses provide type matching while the base finalizes matcher registration and check execution. The base also registers preprocessor callbacks for include insertion and stores options.

## Dependencies
Depends on clang-tidy base APIs, `IncludeInserter`, AST matcher internals, and LLVM `StringRef`.

## Integration points
`MakeSharedCheck` and `MakeUniqueCheck` inherit this base. Configuration controls include style, make function name/header, macro handling, and default-initialization handling.

## Risks
Final `registerMatchers` and `check` mean subclasses cannot alter control flow except through the type matcher and language-support override.

## Test/build signals
Build validates subclass overrides and base final methods. Tests should cover shared behavior through both make-shared and make-unique.
