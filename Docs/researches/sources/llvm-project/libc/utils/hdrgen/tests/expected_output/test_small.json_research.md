# Research: sources/llvm-project/libc/utils/hdrgen/tests/expected_output/test_small.json

## Purpose
Expected JSON fixture emitted by hdrgen JSON mode for the corresponding YAML input, used for byte-for-byte integration test comparison.

## Important APIs/Data Structures
- JSON root type: `list` with 1 item(s).
- First object keys: `name`, `standards`, `includes`.

## Control Flow
The file is not executed; `test_integration.py` compares generated output against this golden text to validate hdrgen behavior.

## Dependencies
- Depends on hdrgen JSON serialization shape remaining stable.

## Integration Points
- Integrates with `sources/llvm-project/libc/utils/hdrgen/tests/test_integration.py`, the `hdrgen` CLI wrappers, and CMake `check-hdrgen` wiring.

## Risks
Golden output can become stale when generator formatting or ordering changes. Byte-for-byte comparisons make intentional updates explicit but can also fail on harmless whitespace churn.

## Test/Build Signals
- Primary signal is the hdrgen integration suite, especially generated output comparisons under `tests/expected_output`. CMake exposes this through `hdrgen_integration_test` and `check-hdrgen` when full libc build testing is enabled.
