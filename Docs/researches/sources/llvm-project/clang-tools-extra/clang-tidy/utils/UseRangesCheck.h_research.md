# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/UseRangesCheck.h

## Purpose
`UseRangesCheck.h` declares the reusable clang-tidy base class for replacing iterator algorithm overloads with range overloads.

## Important APIs/data structures
- `Indexes` specifies begin/end argument indexes and which argument becomes the replacement.
- `Signature` groups one or more iterator-pair replacements for an overload.
- `ReverseIteratorDescriptor` configures reverse adaptor names, headers, free reverse functions, and pipe syntax.
- `Replacer` is a ref-counted strategy object for replacement names, headers, and signatures.
- `ReplacerMap` maps function names to replacer strategies.

## Control flow
Derived checks supply a replacer map. The base registers matchers, detects eligible calls, creates diagnostics, applies function/header/range argument rewrites, and stores include style.

## Dependencies
The header depends on clang-tidy, `IncludeInserter`, Clang AST/diagnostic types, and LLVM intrusive pointers/string maps.

## Integration points
It is intended for modernize/performance checks that convert calls such as iterator-pair algorithms to ranges algorithms.

## Risks
Derived replacers must provide non-empty signatures and correct argument indexes. Incorrect reverse descriptors or header names can produce uncompilable fix-its.

## Test/build signals
Builds validate derived class contracts. Tests should exercise derived replacers rather than only the abstract base.
