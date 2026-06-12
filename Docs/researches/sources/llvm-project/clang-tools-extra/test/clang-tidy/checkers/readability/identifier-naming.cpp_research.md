# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming.cpp

## Purpose
This is the main comprehensive test for `readability-identifier-naming`. It configures nearly every naming category and verifies diagnostics and fix-its across namespaces, macros, classes, methods, variables, constants, templates, concepts, aliases, enums, pointers, coroutines, structured bindings, redeclarations, and headers.

## Important APIs/Data Structures
The file includes system and user header fixtures, uses namespace `FOO_NS`, declares `my_class`, inheritance hierarchies, templated override classes, CRTP templates, structured binding holders, template aliases, macro-generated names, pointer naming cases, redeclaration namespaces, coroutine-related fixtures, forward declarations, and enum/function-pointer edge cases.

## Control Flow
Runtime flow is secondary. The test is organized as a sequence of declarations and use sites that force the checker through classification, case conversion, prefix/suffix insertion, reference update, macro-safety checks, header-filter behavior, template instantiation behavior, and redeclaration reconciliation.

## Dependencies
It depends on `%check_clang_tidy`, C++20, many inline check options, `-fno-delayed-template-parsing`, `-Dbad_macro`, user and system input headers, and an empty `-header-filter` to suppress direct header declaration rewrites.

## Integration Points
This file is the central integration surface for the identifier naming checker and its fix-it engine. It also documents interactions with macro expansion, header filtering, system headers, C++20 concepts/coroutines, and pointer-specific rules.

## Risks
The breadth makes it sensitive to AST classification changes. High-risk areas include macro token pasting, constructors/destructors, overridden virtual methods, template-dependent references, structured bindings, pointer categories, and declarations from headers.

## Test/Build Signals
The `RUN:` command drives clang-tidy and FileCheck. The expected diagnostics, no-warning comments, and precise fix-it lines are the validation contract; the file is unsupported on powerpc64le for a historical issue.
