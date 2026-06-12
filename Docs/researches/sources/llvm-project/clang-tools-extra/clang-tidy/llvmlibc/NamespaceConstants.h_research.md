# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvmlibc/NamespaceConstants.h

## Purpose
Centralizes namespace macro spelling constants used by LLVM libc clang-tidy checks.

## Important APIs/Data Structures
Defines four `llvm::StringRef` constants: `RequiredNamespaceRefStart`, `RequiredNamespaceRefMacroName`, `RequiredNamespaceDeclStart`, and `RequiredNamespaceDeclMacroName`.

## Control Flow
There is no runtime control flow beyond static constant initialization. Checks include this header and compare namespace names, macro names, and diagnostic text against the shared constants.

## Dependencies
Depends on `llvm/ADT/StringRef.h`.

## Integration Points
Used by `CalleeNamespaceCheck` and `ImplementationInNamespaceCheck` to enforce consistent `LIBC_NAMESPACE` and `LIBC_NAMESPACE_DECL` policy.

## Risks
Constants are declared `const static` in a header, giving internal linkage in each translation unit. Changing the strings updates diagnostics and enforcement policy across checks.

## Test/Build Signals
Build signal is compilation of llvmlibc checks that include this header. Tests should assert diagnostics mention the expected macro names and namespace prefix.
