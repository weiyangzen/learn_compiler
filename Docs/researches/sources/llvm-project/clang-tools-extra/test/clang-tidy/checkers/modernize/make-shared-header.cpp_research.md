# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/make-shared-header.cpp

## Purpose
This test verifies custom factory and header insertion options for `modernize-make-shared`.

## Important APIs/Data Structures
- RUN configures `modernize-make-shared.MakeSmartPtrFunction: 'my::MakeShared'` and `MakeSmartPtrFunctionHeader: 'make_shared_util.h'`.
- The file includes `<memory>` and expects insertion of `#include "make_shared_util.h"`.
- Function `f()` contains a `std::shared_ptr<int>(new int(1))` pattern to rewrite.

## Control Flow
The check sees a raw `new` wrapped in `std::shared_ptr`, replaces it with the configured factory function, and inserts the configured header.

## Dependencies
It depends on clang-tidy configuration parsing and include insertion. The source itself only includes `<memory>`.

## Integration Points
This integrates make-shared with configurable factory names and non-system header insertion.

## Risks
A regression could hard-code `std::make_shared`, miss the custom include, or choose angle brackets instead of quotes for the configured header spelling.

## Test/Build Signals
Passing requires `%check_clang_tidy` to produce the expected custom include and factory-call fix.
