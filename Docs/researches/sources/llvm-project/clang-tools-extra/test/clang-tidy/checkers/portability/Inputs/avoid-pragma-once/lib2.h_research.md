# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/portability/Inputs/avoid-pragma-once/lib2.h
## Purpose
This source is a clang-tidy test asset for `portability-avoid-pragma-once`. It checks headers that use `#pragma once` and reports the portability preference for include guards. The file has 1 source lines, 0 diagnostic expectation markers, 0 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker or fixture role: `portability-avoid-pragma-once`
- No concrete declarations; this fixture is intentionally minimal or empty so include handling is the observable behavior.

## Control Flow
The file is a fixture, so control flow is limited to preprocessing and declaration parsing when included by a clang-tidy lit test.

## Dependencies
- This file depends on the driver test that places its directory on an include path or system include path.
- Semantically depends on preprocessor include classification, target syntax support, or portability checker options.

## Integration Points
This file integrates as a test fixture under `clang-tools-extra/test/clang-tidy/checkers`. It is reached through include search paths configured by nearby driver tests, so its path and basename are part of the tested behavior.
It is consumed by `avoid-pragma-once.cpp`, whose header filter makes diagnostics in included headers visible.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior. Because this is an input file, adding realistic library content can accidentally change which includes or declarations the driver observes.

## Test/Build Signals
- Standalone lit test: no; it is validated indirectly when included by its driver test.
- Language mode is C++ or header parsing under the driver command.
