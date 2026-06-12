# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/Inputs/duplicate-include/duplicate-include.h
## Purpose
This source is a clang-tidy test asset for `readability-duplicate-include`. It provides fixture coverage for duplicate include detection, include guard handling, and system-header include normalization. The file has 15 source lines, 1 diagnostic expectation markers, 1 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker or fixture role: `readability-duplicate-include`
- Preprocessor entries: `#define READABILITY_DUPLICATE_INCLUDE_H`
Representative declarations and stubs used by the matcher include:
- `#define READABILITY_DUPLICATE_INCLUDE_H`
- `extern int g;`
- `extern int h;`
- `extern int i;`

## Control Flow
The header is parsed through the duplicate-include driver, enters its include guard, includes the same helper twice, and then exposes declarations used to verify that fix-its remove only the redundant include.
The observable test flow is anchored by these sampled expectations:
- `message: :[[@LINE-2]]:1: warning: duplicate include`
- `fix: extern int g;`

## Dependencies
- Direct includes/imports: `#include "duplicate-include2.h"`
- This file depends on the driver test that places its directory on an include path or system include path.
- Semantically depends on readability-check matcher configuration and fixture include behavior.

## Integration Points
This file integrates as a test fixture under `clang-tools-extra/test/clang-tidy/checkers`. It is reached through include search paths configured by nearby driver tests, so its path and basename are part of the tested behavior.
It is consumed by duplicate-include tests where include guard shape, basename normalization, and system directory placement affect the result.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior. Because this is an input file, adding realistic library content can accidentally change which includes or declarations the driver observes.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: no; it is validated indirectly when included by its driver test.
- Expected diagnostic assertions: 1 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
