# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/MSVCUndecoratedNameParser.cpp

## Purpose
Implements parsing utilities for MSVC undecorated C++ names, splitting scoped names while respecting template and quoted local-name syntax.

## Important APIs/data structures
Defines MSVCUndecoratedNameParser constructor, IsMSVCUndecoratedName, ExtractContextAndIdentifier, and DropScope. Important data structure is the vector of MSVCUndecoratedNameSpecifier objects built with full-name and base-name slices.

## Control flow
The constructor special-cases dynamic initializer/destructor names, then scans characters with a stack and open-angle-bracket count. It ignores :: inside templates and backtick-quoted segments, emits specifiers at real scope separators, and appends the final base. Helpers construct a parser and return context/identifier or base name.

## Dependencies
Depends on MSVCUndecoratedNameParser.h, LLVM StringRef/ArrayRef through the header, and standard stack.

## Integration points
Used by C++ name handling code that must interpret MSVC-style undecorated names without treating template operators or quoted compiler-generated names as scope separators.

## Risks
The parser is heuristic and string-syntax based. Operators '<'/'<<', unmatched quotes/brackets, unusual compiler names, or future MSVC spelling changes can produce incorrect context splits.

## Test/build signals
No tests in file. Runtime/unit validation should cover nested scopes, templates with :: in arguments, operator< and operator<<, backtick quoted names, dynamic initializers, DropScope, and ExtractContextAndIdentifier.
