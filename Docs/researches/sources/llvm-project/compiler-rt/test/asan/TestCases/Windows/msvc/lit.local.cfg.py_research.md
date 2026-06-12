# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/msvc/lit.local.cfg.py
## Purpose
This local lit configuration constrains the sibling MSVC ASan tests to the MSVC ABI environment by setting test-runner features and unsupported conditions.

## Important APIs/Data Structures
- No substantial C/C++ APIs are declared; this file is primarily configuration or lit metadata.

## Control Flow
The Python config mutates the lit `config` object at import time, so the test runner sees the unsupported/feature settings before collecting sibling tests.

## Dependencies
- No explicit includes or lit gating were observed in the file; it depends on the surrounding lit compile command when present.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.

## Risks
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.

## Test/Build Signals
- No explicit RUN/CHECK signal was found; validation is implicit in compilation or assertions inside the test source.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
