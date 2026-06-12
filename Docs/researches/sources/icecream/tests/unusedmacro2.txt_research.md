# Research: sources/icecream/tests/unusedmacro2.txt

## Purpose
This file stores a second accepted warning-output baseline for `unusedmacro.cpp`. Unlike `unusedmacro1.txt`, it includes the caret line under the macro definition.

## Important APIs/Data Structures
- Diagnostic payload:
  `unusedmacro.cpp:1:0: warning: macro "FOO" is not used [-Wunused-macros]`
  source echo `#define FOO bar`
  caret marker `^`

## Control Flow
None. This is static comparison data for stderr validation.

## Dependencies
- Tied semantically to `unusedmacro.cpp` and a compiler/frontend that emits caret diagnostics in this older format.
- Consumed by shell-based comparison logic rather than compiled.

## Integration Points
- Complements the other unused-macro baseline files to absorb frontend formatting differences while keeping the semantic warning expectation constant.
- Helps remote/local stderr comparison remain stable even when diagnostics include column visualization.

## Risks
- Caret placement and surrounding whitespace are especially sensitive to compiler release changes.
- If a harness normalizes whitespace poorly, this baseline can cause false mismatches.

## Test/Build Signals
- Matching this file confirms that the warning was emitted with source echo plus caret annotation.
- Divergence often reflects presentation changes rather than source-behavior changes, so the harness must interpret failures carefully.
