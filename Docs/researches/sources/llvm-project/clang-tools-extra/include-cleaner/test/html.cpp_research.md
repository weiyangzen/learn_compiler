# Research: sources/llvm-project/clang-tools-extra/include-cleaner/test/html.cpp

## Purpose
Regression-tests HTML report generation from `clang-include-cleaner -html=-`.

## Important APIs/data structures
Uses lit `RUN` and `FileCheck`, includes `bar.h` and `foo.h`, references `foo()`, and checks for a reference span in generated HTML.

## Control flow
The test invokes the tool with the fixture include directory and pipes stdout to FileCheck.

## Dependencies
Depends on `clang-include-cleaner`, `FileCheck`, `Inputs/foo.h`, `Inputs/bar.h`, and HTML reporter output format.

## Integration points
Validates the CLI's `-html` option and the library HTML reporter.

## Risks
HTML/CSS class or template ID format changes can break this test even if semantics remain similar.

## Test/build signals
The checked `<span class='ref sel' ...>foo</span>()` pattern is the primary signal.
