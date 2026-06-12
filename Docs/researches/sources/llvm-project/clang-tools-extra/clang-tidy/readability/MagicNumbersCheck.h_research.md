# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/MagicNumbersCheck.h

## Purpose
Declares the magic-number readability check and its shared literal-processing template.

## Important APIs/Data Structures
`MagicNumbersCheck` derives from `ClangTidyCheck`. It stores option booleans, raw option strings, sorted ignored integer/float/double vectors, and constants for reserve size and APFloat rounding mode. The templated `checkBoundMatch` performs common filtering and emits diagnostics.

## Control Flow
The implementation registers literal matchers, then `check` calls `checkBoundMatch` for each bound literal type. The template exits early for macros, ignored values, constants, synthetic values, bit-field widths, and ignored user-defined literals.

## Dependencies
Depends on `../ClangTidyCheck.h`, `clang/Lex/Lexer.h`, LLVM `APFloat`, and `SmallVector`.

## Integration Points
Implemented by `MagicNumbersCheck.cpp`. The header-template split lets both integer and floating literal paths share compile-time dispatch to overloaded helpers.

## Risks
Because diagnostic logic lives in the header template, changes here affect both literal kinds. Source text extraction uses token ranges and language options.

## Test/Build Signals
Build instantiates the template for integer and floating literals. Tests should verify all early-exit predicates and emitted literal source text.
