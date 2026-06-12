# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/Inputs/reserved-identifier/user-header.h

## Purpose
Provides a user-header reserved identifier fixture. It is not a standalone checker test; it exists so listed clang-tidy tests can include a controlled declaration/header without depending on platform headers.

## Important APIs/Data Structures
The file is deliberately minimal. Contains declarations/macros that exercise reserved-identifier diagnostics in user code. Key macros include `#define _HEADER_MACRO(m) int m = 0`, `#define __header_macro(m) int m = 0`, `#define header_macro__m(m) int m = 0`, `#define _header_macro(m) int m = 0`. Representative declarations: `namespace _Header_Ns {`; `class _Header_Object {`; `int _Header_Member;`; `float _Header_Global;`; `void _Header_Function() {}`.

## Control Flow
There is no runtime control flow. Its contribution is through preprocessing and name/type availability when another lit test includes it. The source has 58 lines, 0 CHECK directives, and 0 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
No external dependencies inside the header; it is consumed via `-I` paths from nearby clang-tidy tests. No RUN line is present because this file is an included fixture.

## Integration Points
Acts as an input fixture under `Inputs/`, keeping test cases hermetic and making include behavior reproducible. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Because the file is tiny, accidental edits can change the include-resolution or system-header behavior of tests that rely on it. It should stay minimal unless the consuming test changes.

## Test/Build Signals
Build/test signal is indirect: the header must parse when included by nearby lit tests. No CHECK lines are present in this fixture; absence of diagnostics is tested by consumers or by zero-output RUN commands.
