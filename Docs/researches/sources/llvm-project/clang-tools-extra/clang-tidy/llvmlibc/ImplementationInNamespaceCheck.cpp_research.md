# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvmlibc/ImplementationInNamespaceCheck.cpp

## Purpose
Implements a check that top-level LLVM libc implementation declarations are enclosed in the required hidden namespace macro.

## Important APIs/Data Structures
Important APIs are the translation-unit matcher binding direct main-file declarations and `check()`'s namespace validation against `NamespaceConstants.h`.

## Control Flow
The matcher iterates declarations directly under the translation unit that are expanded in the main file, excluding linkage specs and implicit using-directives from anonymous namespaces. `check()` requires the declaration to be a non-anonymous namespace, requires that namespace to come from a macro body expansion, requires hidden visibility, and requires the namespace name to start with `__llvm_libc`, emitting a specific diagnostic for each failure.

## Dependencies
Depends on AST matchers, `NamespaceDecl`, `SourceManager`, visibility attributes, and shared namespace constants.

## Integration Points
Registered as `llvmlibc-implementation-in-namespace`. It validates file structure at the translation-unit boundary rather than individual call sites.

## Risks
The check assumes relevant implementation declarations are direct translation-unit children after preprocessing. It validates macro effects through AST visibility and macro expansion, not by reading the macro definition text.

## Test/Build Signals
Build signal is llvmlibc module compilation. Tests should cover missing namespace, anonymous namespace, plain namespace, wrong visibility, wrong prefix, linkage specs, and implicit using-directive exclusions.
