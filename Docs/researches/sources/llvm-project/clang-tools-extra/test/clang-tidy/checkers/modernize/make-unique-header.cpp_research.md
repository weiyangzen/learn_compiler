# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/make-unique-header.cpp

## Purpose
This test verifies custom factory and header insertion options for `modernize-make-unique`.

## Important APIs/Data Structures
- RUN configures `modernize-make-unique.MakeSmartPtrFunction: 'my::MakeUnique'` and `MakeSmartPtrFunctionHeader: 'make_unique_util.h'`.
- The file includes `<memory>` and expects `#include "make_unique_util.h"`.
- Function `f()` contains a unique pointer construction from `new`.

## Control Flow
The check rewrites the raw-new unique pointer pattern to the configured factory call and inserts the configured header.

## Dependencies
It depends on clang-tidy check options and include insertion. The only source include is `<memory>`.

## Integration Points
This integrates make-unique with customizable factory function names and custom non-system header spelling.

## Risks
A regression could ignore the configured function, insert the wrong include form, or fail to add the custom header when `<memory>` is already present.

## Test/Build Signals
Passing requires the expected custom include and `my::MakeUnique` rewrite in the `%check_clang_tidy` output.
