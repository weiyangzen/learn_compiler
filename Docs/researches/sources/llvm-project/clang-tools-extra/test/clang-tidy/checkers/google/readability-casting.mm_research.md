# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/google/readability-casting.mm

## Purpose
This Objective-C++ regression test verifies that google-readability-casting stays quiet for casts that are required or idiomatic in Objective-C++ and related C++ scaffolding.

## Important APIs/Data Structures
- Checker under test: `google-readability-casting`.
- Top-level execution is defined by file-local `RUN` comments.
- Types modeled: `Enum`, `X`, `Y`, `TemplateStruct`, `E`, `A`, `B`, `S`, `ConvertibleToS`, `ConvertibleToSRef`.
- Macros modeled: `CAST`.
- Callable declarations/examples include: `g`, `f`, `template_function`, `test_templates`, `extern_c_code`, `macros`, `overloaded_function`, `function_casts`, `void`, `S`, `conversions`.

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.
- Important command options: `-xobjective-c++`, `-fobjc-arc`.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `google-readability-casting`.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Macro examples cover source-location behavior; simplifying them can remove important coverage.
- Template cases can vary with language mode and delayed-template-parsing settings.

## Test/Build Signals
- Primary `RUN` signal: `clang-tidy %s -checks=-*,google-readability-casting -- \` `-xobjective-c++ -fobjc-abi-version=2 -fobjc-arc | count 0`.
- No diagnostic/fix markers in this file; for standalone tests this usually asserts a clean run, and for fixtures the including test supplies expectations.
- The command explicitly checks that no warnings or errors are produced.
- Local size signal: 179 source line(s).
