# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/macro-to-enum.c

## Purpose
This C-language test validates `modernize-macro-to-enum` C-specific eligibility rules for converting integral macros into enums.

## Important APIs/Data Structures
- RUN uses `%check_clang_tidy %s modernize-macro-to-enum %t` on a `.c` source.
- Macros with long and long-long suffixes (`TOO_BIG*`) model values that may not fit C enum constraints.
- `BAD_OP` tests the C rule forbidding comma operators in enum initializer expressions.
- `SIZE_OK1` and `SIZE_OK2` are eligible integral macros.

## Control Flow
The check scans macro definitions and should reject C-incompatible enum initializers before grouping eligible adjacent macros. Only `SIZE_OK1` and `SIZE_OK2` are expected to warn.

## Dependencies
No external headers are used. The test depends on clang-tidy's C parsing and macro analysis.

## Integration Points
This integrates macro-to-enum with language-specific enum restrictions and preprocessor macro grouping.

## Risks
A regression could generate invalid C enums for too-large constants or comma expressions, or become too conservative and miss unsigned int-sized constants.

## Test/Build Signals
Passing requires warnings for the `SIZE_OK` group only, with no diagnostics for rejected macro forms.
