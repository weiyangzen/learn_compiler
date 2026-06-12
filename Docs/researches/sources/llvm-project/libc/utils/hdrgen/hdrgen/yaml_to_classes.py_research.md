# Research: sources/llvm-project/libc/utils/hdrgen/hdrgen/yaml_to_classes.py

## Purpose
Converts hdrgen YAML dictionaries into `HeaderFile`, `Macro`, `Type`, `Enumeration`, `Object`, and `Function` instances and provides a small YAML editing CLI for adding functions.

## Important APIs/Data Structures
- Classes: None visible in this file.
- Functions: `yaml_to_classes`, `load_yaml_file`, `fill_public_api`, `parse_function_details`, `add_function_to_yaml`, `main`.
- Module dependencies/imports: `yaml`, `argparse`, `pathlib`, `hdrgen.enumeration`, `hdrgen.function`, `hdrgen.header`, `hdrgen.macro`, `hdrgen.object`, plus 1 more.

## Control Flow
`yaml_to_classes()` reads top-level metadata, sorts types/functions/objects, validates guarded types against same-file macro headers, groups guarded functions after unguarded ones, and returns a populated header. The CLI can add a function to YAML before loading and rendering.

## Dependencies
- Python imports: `yaml`, `argparse`, `pathlib`, `hdrgen.enumeration`, `hdrgen.function`, `hdrgen.header`, `hdrgen.macro`, `hdrgen.object`, `hdrgen.type`.

## Integration Points
- Integrates with `sources/llvm-project/libc/utils/hdrgen/tests/test_integration.py`, the `hdrgen` CLI wrappers, and CMake `check-hdrgen` wiring.

## Risks
`--add_function` mutates YAML and relies on a fixed six-field command-line shape. Guard validation only checks the current YAML file, so merge files must still preserve compatible macro/type relationships.

## Test/Build Signals
- Primary signal is the hdrgen integration suite, especially generated output comparisons under `tests/expected_output`. CMake exposes this through `hdrgen_integration_test` and `check-hdrgen` when full libc build testing is enabled.
