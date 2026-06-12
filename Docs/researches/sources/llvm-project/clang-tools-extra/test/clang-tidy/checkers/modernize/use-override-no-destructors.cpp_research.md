# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-override-no-destructors.cpp

## Purpose
This test verifies the `IgnoreDestructors` option for `modernize-use-override`.

## Important APIs/Data Structures
`Base` declares a virtual destructor and virtual `f`; `Simple` overrides both.

## Control Flow
The run sets `modernize-use-override.IgnoreDestructors: true`. The destructor should not warn, while `f` should be fixed to `override`.

## Dependencies
It depends on check option parsing and Clang's distinction between destructors and ordinary virtual methods.

## Integration Points
The file validates per-declaration filtering before normal override diagnostics and fixes are generated.

## Risks
The check could ignore all methods after enabling the option, or still warn on destructors despite project policy.

## Test/Build Signals
Passing requires no warning on `~Simple()` and a warning/fix for `void f()`.
