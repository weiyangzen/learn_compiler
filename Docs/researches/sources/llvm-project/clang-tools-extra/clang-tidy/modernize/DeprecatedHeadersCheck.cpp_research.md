# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/DeprecatedHeadersCheck.cpp

## Purpose
Implements `modernize-deprecated-headers`, replacing C standard headers such as `<stdio.h>` with C++ headers such as `<cstdio>` and removing C compatibility headers that have no effect in C++.

## Important APIs/data structures
`IncludeModernizePPCallbacks` collects `IncludeMarker` records during preprocessing. It owns maps from C headers to C++ headers and a delete set for `stdalign.h`, `stdbool.h`, and `iso646.h`. `ExternCRefutationVisitor` removes markers wrapped by braced `extern "C"` blocks.

## Control flow
Construction reads `CheckHeaderFile`. `registerPPCallbacks` installs include tracking. `registerMatchers` binds the translation unit solely to get an AST context. `check` traverses the AST to suppress extern C wrapped includes, then emits replacement or removal diagnostics. `onEndOfTranslationUnit` clears pending include markers.

## Dependencies
Depends on clang preprocessor callbacks, recursive AST visitor, source manager, language options, and LLVM string maps/sets.

## Integration points
The header defines `IncludeMarker` and the option. Diagnostics attach fix-its to include filename ranges or full directive ranges.

## Risks
Only system headers with standard names are considered, preventing local shadowed headers from being rewritten. Suppression depends on source-order comparison and braced extern C blocks.

## Test/build signals
Tests should cover C++98 and C++11 header mappings, delete headers, local header shadowing, system-header detection, header-file option behavior, extern C suppression, and state clearing across translation units.
