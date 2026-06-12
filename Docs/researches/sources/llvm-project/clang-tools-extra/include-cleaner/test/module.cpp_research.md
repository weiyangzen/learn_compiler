# Research: sources/llvm-project/clang-tools-extra/include-cleaner/test/module.cpp

## Purpose
Tests that `clang-include-cleaner` can edit compilable code that has module layering violations.

## Important APIs/data structures
Uses lit `RUN`, copies to `%t.cpp`, invokes `clang-include-cleaner -edit` with module flags, includes `"a.h"`, and uses `FileCheck` with `EDIT-NOT`.

## Control flow
The test copies itself, runs the tool with implicit modules and strict decluse flags, then checks the edited file no longer contains the include line.

## Dependencies
Depends on `Inputs/modules/a.h`, module compiler flags, `clang-include-cleaner`, and `FileCheck`.

## Integration points
Validates CLI handling of module-related diagnostics after the action disables module decl-use checks.

## Risks
Module behavior and diagnostics are compiler-version sensitive. The test assumes the source remains compilable enough for analysis.

## Test/build signals
The absence of `#include "a.h"` after edit is the key signal.
