# Research: sources/llvm-project/libc/utils/hdrgen/hdrgen/yaml_functions_sorted.py

## Purpose
Utility script for normalizing the order of `functions` entries in an hdrgen YAML file.

## Important APIs/Data Structures
- Classes: None visible in this file.
- Functions: `sort_yaml_functions`, `main`.
- Module dependencies/imports: `yaml`, `os`.

## Control Flow
It loads YAML, sorts the `functions` list by name, writes the YAML back, and exposes a small CLI around that operation.

## Dependencies
- Python imports: `yaml`, `os`.

## Integration Points
- Integrates with `sources/llvm-project/libc/utils/hdrgen/tests/test_integration.py`, the `hdrgen` CLI wrappers, and CMake `check-hdrgen` wiring.

## Risks
This is a formatting/mutation helper; running it rewrites YAML and can alter comments or formatting because it round-trips through PyYAML.

## Test/Build Signals
- Primary signal is the hdrgen integration suite, especially generated output comparisons under `tests/expected_output`. CMake exposes this through `hdrgen_integration_test` and `check-hdrgen` when full libc build testing is enabled.
