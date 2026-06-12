# Research: sources/llvm-project/libc/utils/hdrgen/hdrgen/function.py

## Purpose
Defines the function symbol representation used by hdrgen to render libc function declarations and extract signature type dependencies.

## Important APIs/Data Structures
- Classes: `Function`.
- Functions: None visible in this file.
- Module dependencies/imports: `re`, `hdrgen.symbol`, `hdrgen.type`.

## Control Flow
The class stores return type, name, argument type strings, optional standards, guard, and attributes. Rendering builds the declaration with optional attribute prefixing and guard wrapping; signature analysis parses return and argument strings through `Type` helpers.

## Dependencies
- Python imports: `re`, `hdrgen.symbol`, `hdrgen.type`.

## Integration Points
- Integrates with `sources/llvm-project/libc/utils/hdrgen/tests/test_integration.py`, the `hdrgen` CLI wrappers, and CMake `check-hdrgen` wiring.

## Risks
Signature parsing is regex/string based, so unusual declarator syntax can produce missing or spurious type dependencies. Attribute strings are emitted as provided and can affect include inference.

## Test/Build Signals
- Primary signal is the hdrgen integration suite, especially generated output comparisons under `tests/expected_output`. CMake exposes this through `hdrgen_integration_test` and `check-hdrgen` when full libc build testing is enabled.
