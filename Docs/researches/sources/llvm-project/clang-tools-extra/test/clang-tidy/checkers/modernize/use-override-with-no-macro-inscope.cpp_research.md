# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-override-with-no-macro-inscope.cpp

## Purpose
This test checks diagnostic behavior when custom override/final macro spellings are configured but not defined in the source.

## Important APIs/Data Structures
`Base` and `SimpleCases` provide a destructor and two virtual methods. Commented-out macro definitions document the absent `CUSTOM_OVERRIDE` and `CUSTOM_FINAL`.

## Control Flow
The run configures `OverrideSpelling` and `FinalSpelling` to the absent macros. Warnings are expected, but `CHECK-FIXES` confirms no replacements are made.

## Dependencies
It depends on macro-scope detection and check configuration parsing.

## Integration Points
The file validates the boundary between diagnostics and safe fix-its for project-specific annotation macros.

## Risks
Inserting undefined macros would make code fail to compile. Suppressing diagnostics entirely would hide missing override annotations.

## Test/Build Signals
Passing requires warnings mentioning the custom spellings and unchanged fixed output.
