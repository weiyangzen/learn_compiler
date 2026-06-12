# Research: sources/llvm-project/clang-tools-extra/include-cleaner/test/tool.cpp

## Purpose
Main CLI regression test for `clang-include-cleaner` insert/remove/print/edit/header-filter behavior.

## Important APIs/data structures
Includes `foobar.h`, references `foo()`, and uses many lit `RUN`/`FileCheck` prefixes for `-print=changes`, `-disable-remove`, `-disable-insert`, `--ignore-headers`, `--only-headers`, `-print`, `-edit`, compile database remapping, and deprecated flags.

## Control flow
Each `RUN` invokes the CLI with different flags, then checks symbolic change output or edited file content. One scenario creates a temporary compile database and verifies edits land on the intended path.

## Dependencies
Depends on fixture headers under `Inputs`, `clang-include-cleaner`, shell utilities, `FileCheck`, and compile database support.

## Integration points
Exercises the end-to-end tool: frontend action recording, analysis, include fixing, output modes, edit mode, header filters, deprecated flag warnings, and path remapping.

## Risks
This test is sensitive to exact diagnostic text, include ordering, path handling, regex filtering, and clang-format cleanup behavior.

## Test/build signals
Expected removal of `"foobar.h"`, insertion of `"foo.h"`, correct filter behavior, edited file content, and deprecated-warning text are the key signals.
