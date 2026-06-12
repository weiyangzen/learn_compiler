# Research: sources/llvm-project/libc/utils/hdrgen/hdrgen/main.py

## Purpose
Provides the main `hdrgen` command used by tests/build rules to render headers, proxy headers, JSON summaries, and depfiles from one or more YAML inputs.

## Important APIs/Data Structures
- Classes: None visible in this file.
- Functions: `main`.
- Module dependencies/imports: `argparse`, `json`, `sys`, `pathlib`, `hdrgen.header`, `hdrgen.yaml_to_classes`.

## Control Flow
Arguments select header, JSON, proxy, depfile, write-if-changed, and entry-point modes. The loader reads the primary YAML, recursively loads `merge_yaml_files`, rejects merge files with their own `header`, merges symbols, validates, and writes the chosen output only when needed.

## Dependencies
- Python imports: `argparse`, `json`, `sys`, `pathlib`, `hdrgen.header`, `hdrgen.yaml_to_classes`.

## Integration Points
- Integrates with `sources/llvm-project/libc/utils/hdrgen/tests/test_integration.py`, the `hdrgen` CLI wrappers, and CMake `check-hdrgen` wiring.

## Risks
Non-JSON mode accepts exactly one YAML input. Dependency tracking is manually maintained through `files_read`, so new template or merge reads must update that set to keep depfiles accurate.

## Test/Build Signals
- Primary signal is the hdrgen integration suite, especially generated output comparisons under `tests/expected_output`. CMake exposes this through `hdrgen_integration_test` and `check-hdrgen` when full libc build testing is enabled.
