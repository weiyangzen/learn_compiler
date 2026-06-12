# Research: sources/llvm-project/libc/utils/hdrgen/tests/test_integration.py

## Purpose
Integration test suite for hdrgen command-line behavior and fixture parity.

## Important APIs/Data Structures
- Classes: `TestHeaderGenIntegration`.
- Functions: `main`.
- Module dependencies/imports: `argparse`, `subprocess`, `sys`, `unittest`, `pathlib`.

## Control Flow
Tests invoke hdrgen through `subprocess`, write outputs into a requested output directory, and compare generated headers/JSON/proxy outputs against `tests/expected_output`. Cases cover custom templates, macro-only headers, function/type guarding, subdirectory inputs, sorting, JSON mode, and merge behavior.

## Dependencies
- Python imports: `argparse`, `subprocess`, `sys`, `unittest`, `pathlib`.

## Integration Points
- Integrates with `sources/llvm-project/libc/utils/hdrgen/tests/test_integration.py`, the `hdrgen` CLI wrappers, and CMake `check-hdrgen` wiring.

## Risks
Tests assert byte-level output equivalence, so intended formatting changes require fixture updates. The suite depends on Python path/layout assumptions that expose the local `hdrgen` package.

## Test/Build Signals
- Primary signal is the hdrgen integration suite, especially generated output comparisons under `tests/expected_output`. CMake exposes this through `hdrgen_integration_test` and `check-hdrgen` when full libc build testing is enabled.
