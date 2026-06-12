# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/named-parameter.cpp

## Purpose
Tests `readability-named-parameter`, ensuring function declarations, definitions, methods, constructors, templates, operators, and macros use named parameters where appropriate.

## Important APIs/Data Structures
Defines free functions, class methods, constructors, templates, macros, and declarations with unnamed parameters. It also tests the `InsertPlainNamesInForwardDecls` option.

## Control Flow
The default run inserts comment-style names in forward declarations, while the `PLAIN-NAMES` run inserts plain names. The file checks warnings and fixes across many declaration forms and suppresses cases that already have names.

## Dependencies
Depends on clang declaration parsing, parameter source ranges, macro awareness, and clang-tidy option parsing.

## Integration Points
Provides high-coverage regression data for a source-rewrite check that must preserve declarations while improving parameter readability.

## Risks
Generated names can conflict, change ABI-visible definitions, or produce invalid syntax around function pointers and macros. Forward declarations and definitions need different treatment.

## Test/Build Signals
Passing requires 34 diagnostic checks and 34 fix checks across the default and `PLAIN-NAMES` configurations.
