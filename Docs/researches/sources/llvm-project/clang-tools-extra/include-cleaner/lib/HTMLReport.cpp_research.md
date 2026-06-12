# Research: sources/llvm-project/clang-tools-extra/include-cleaner/lib/HTMLReport.cpp

## Purpose
Generates an interactive HTML report explaining include-cleaner references, providers, inserted includes, and unused/used include status.

## Important APIs/data structures
Defines CSS/JS strings, helpers `describeSymbol`, `printDetails`, `refType`, internal `Reporter`, and `writeHTMLReport`.

## Control flow
`writeHTMLReport` walks AST roots and macro references, filters to main/preamble locations, and feeds references to `Reporter`. `Reporter` resolves locations/providers/includes, builds hover templates, emits synthetic inserted include lines, annotates include lines, and wraps explicit/implicit references in HTML spans.

## Dependencies
Depends on `AnalysisInternal.h`, `IncludeSpeller.h`, `Types.h`, clang AST/source/lexer/preprocessor APIs, stdlib mappings, and LLVM output utilities.

## Integration points
Used by the CLI `-html` option for debugging and explanation. It duplicates some logic from `walkUsed` and calls internal provider discovery helpers.

## Risks
The file explicitly warns that logic may diverge from `walkUsed`. HTML output depends on token offsets, escaping, lexer token length, and non-overlapping references.

## Test/build signals
`test/html.cpp` checks that an HTML report marks a `foo` reference with expected span structure.
