# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/clang_llvm_roundtrip/simplified_template_names_noncanonical_type_units.cpp

## Purpose
Verifies simplified template names with noncanonical local types and DWARF type units across multiple translation units.

## Important APIs/Data Structures
Uses split-file sections for `header.h`, `a.cpp`, and `b.cpp`, local lambda/anonymous struct types inside inline functions, and template instantiations with `decltype(f1())`/`decltype(f2())`.

## Control Flow
Lit creates an include directory, builds two TUs with `-gsimple-template-names=mangled`, `-debug-forward-template-params`, C++20, and `-fdebug-types-section`, then runs `llvm-dwarfdump --verify`.

## Dependencies
Depends on clang, llvm-dwarfdump, split-file, Itanium ABI host triple, and non-Darwin support.

## Integration Points
Covers cross-TU debug type-unit generation for noncanonical local types named through simplified template machinery.

## Risks
The test is sensitive to debug type-unit verifier behavior and local type naming across include paths.

## Test/Build Signals
RUN succeeds if the linked executable's DWARF verifies without errors.
