# Research: sources/llvm-project/libcxx/test/libcxx-03/lint/lint_headers.sh.py

## Purpose
This file Python lit test that scans libc++ headers for local header-order/lint invariants, especially consecutive include ordering and GCC system-header pragmas. It belongs to the test-suite linting portion of the requested subset.

Source intent cues:
- Verify that each run of consecutive #include directives
- in each libcxx/include/ header is maintained in alphabetical order.

## Important APIs/Data Structures
- libc++ internal names: `__config`, `__config_site`, `__pstl`, `__undef_macros`, `__name__`, `__main__`, `__file__`.
- local functions/helpers: `exclude_from_consideration`, `return`, `check_for_pragma_GCC_system_header`, `print`, `pretty`, `in`, `open`, `exclude_from_consideration`, `check_for_pragma_GCC_system_header`.

Observed includes:
- None directly declared in this source.

## Control Flow
The script walks libc++ include headers, filters excluded paths, checks consecutive include blocks and pragma placement, accumulates violations, and exits nonzero when a lint rule fails.

## Dependencies
No C/C++ include directives are present; dependencies are Python/lit objects available in the lit execution environment.
No local lit feature directives are declared in the file.

## Integration Points
Integrates with the libc++ lit suite for test-suite linting; it is intended to run against the frozen C++03 header implementation while still covering ABI or compatibility behavior used by newer dialects where gated.

## Risks
- generator output can drift when header inventories, module partitions, or trace formats change.

## Test/Build Signals
This is a Python lit/generator test: success means the script emits or validates the expected test artifacts without errors. Assertion/static assertion count observed in the source: `0`.

Lit/source directives:
- No file-local lit directives.
