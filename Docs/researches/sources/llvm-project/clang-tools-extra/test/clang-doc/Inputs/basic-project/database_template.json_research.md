# Research: sources/llvm-project/clang-tools-extra/test/clang-doc/Inputs/basic-project/database_template.json

## Purpose
Compile database template for the clang-doc basic project fixture, with `$test_dir` placeholder paths for Calculator, Circle, and Rectangle translation units.

## Important APIs/Data Structures
JSON compilation database entries with `directory`, `command`, and `file` fields.

## Control Flow
Tests substitute `$test_dir`, then clang-doc uses the compile commands to parse each source with `clang++` and `-I./include`.

## Dependencies
Depends on the basic-project include and src files in this fixture tree.

## Integration Points
Feeds project-style clang-doc tests that need multiple translation units instead of a single `%s` source.

## Risks
Placeholder substitution and relative include paths must stay aligned with the fixture directory layout.

## Test/Build Signals
Valid JSON and successful clang-doc parsing of all three listed source files are the build/test signals.
