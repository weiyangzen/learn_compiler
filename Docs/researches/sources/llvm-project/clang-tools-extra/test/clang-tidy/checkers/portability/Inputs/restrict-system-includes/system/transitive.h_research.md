# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/portability/Inputs/restrict-system-includes/system/transitive.h
## Purpose
This source is a clang-tidy test asset for `portability-restrict-system-includes`. It checks configured allow/deny policies for system includes, including glob and transitive include behavior. This strict-mode variant broadens string-concatenation detection into call arguments and nested concatenation expressions. The file has 3 source lines, 0 diagnostic expectation markers, 0 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker or fixture role: `portability-restrict-system-includes`
- No concrete declarations; this fixture is intentionally minimal or empty so include handling is the observable behavior.

## Control Flow
The header has no driver of its own; it participates when a restrict-system-includes test includes it and Clang resolves its nested system includes. Its control contribution is the include chain, not runtime execution.

## Dependencies
- Direct includes/imports: `#include <r.h>`, `#include <t.h>`, `#include <s.h>`
- This file depends on the driver test that places its directory on an include path or system include path.
- Semantically depends on preprocessor include classification, target syntax support, or portability checker options.

## Integration Points
This file integrates as a test fixture under `clang-tools-extra/test/clang-tidy/checkers`. It is reached through include search paths configured by nearby driver tests, so its path and basename are part of the tested behavior.
It also integrates with the synthetic `Inputs/restrict-system-includes` header tree, where whether a file is treated as system or user input is part of the assertion.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior. Because this is an input file, adding realistic library content can accidentally change which includes or declarations the driver observes.

## Test/Build Signals
- Standalone lit test: no; it is validated indirectly when included by its driver test.
- Language mode is C++ or header parsing under the driver command.
