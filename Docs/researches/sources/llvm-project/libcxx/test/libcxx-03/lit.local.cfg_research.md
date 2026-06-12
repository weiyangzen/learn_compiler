# Research: sources/llvm-project/libcxx/test/libcxx-03/lit.local.cfg

## Purpose
This file gates the entire libc++ C++03 frozen-header test subtree so these tests run only when the `FROZEN-CXX03-HEADERS-FIXME` feature is available. It belongs to the libc++ test-suite infrastructure portion of the requested subset.

Source intent cues:
- The tests in this directory need to run Python

## Important APIs/Data Structures
- lit `config`/Python script variables are the primary data structures in this infrastructure file.

Observed includes:
- None directly declared in this source.

## Control Flow
The file imports `os`, computes the path corresponding to the mirrored `std` test directory when applicable, and calls `config.load_from_path(...)`; the top-level libcxx-03 config instead sets `config.unsupported` when the frozen-header feature is absent.

## Dependencies
No C/C++ include directives are present; dependencies are Python/lit objects available in the lit execution environment.
No local lit feature directives are declared in the file.

## Integration Points
Integrates with LLVM lit by shaping how the surrounding directory inherits substitutions, unsupported features, and mirrored standard-test configuration.

## Risks
- the main risk is silent semantic drift if assertions do not cover all edge cases around this focused regression.

## Test/Build Signals
This is lit configuration: success is observed indirectly when the surrounding tests inherit the expected features and substitutions. Assertion/static assertion count observed in the source: `0`.

Lit/source directives:
- No file-local lit directives.
