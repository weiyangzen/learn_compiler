# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/OperatorsRepresentationCheck.h

## Purpose
Declares the readability check that enforces consistent textual representation of C++ binary, unary, and overloaded operators. The implementation is outside this listed subset, so this file is the public contract used by the readability module.

## Important APIs/Data Structures
`OperatorsRepresentationCheck` derives from `ClangTidyCheck`. It exposes `registerMatchers`, `check`, `storeOptions`, `isLanguageVersionSupported`, and `getCheckTraversalKind`. Private helpers split matcher registration into binary, unary, and overloaded operator paths. The check stores configured `BinaryOperators` and `OverloadedOperators` as `std::vector<StringRef>`.

## Control Flow
The clang-tidy framework constructs the check, asks it to store/read options, registers AST matchers, then invokes `check` for matches. The private registration helpers imply separate match pipelines per operator category.

## Dependencies
Includes `../ClangTidyCheck.h` and `<vector>`. It depends on clang AST matcher types through the base class signatures.

## Integration Points
Registered by `ReadabilityTidyModule.cpp` as `readability-operators-representation`. Options persisted by `storeOptions` must align with the implementation and user documentation.

## Risks
Header and implementation option names can drift. `StringRef` vectors require option backing strings to remain alive as expected by the implementation.

## Test/Build Signals
Build coverage comes from compiling the readability clang-tidy module. Behavioral tests should exercise binary, unary, overloaded operator forms, language gating, traversal behavior, and option serialization.
