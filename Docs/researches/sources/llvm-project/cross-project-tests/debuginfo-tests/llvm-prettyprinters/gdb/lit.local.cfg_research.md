# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/llvm-prettyprinters/gdb/lit.local.cfg

## Purpose
LLVM pretty-printer regression fixture for debugger display of LLVM/MLIR data structures.

## Important APIs/Data Structures
- Python/config imports: lit.util.
- configuration keys touched: config.unsupported, config.suffixes.

## Control Flow
- The file is interpreted by the surrounding test harness rather than executing a large local algorithm.

## Dependencies
- imports lit.util

## Integration Points
- Integrated with debugger pretty-printer tests and CMake/lit configuration for LLVM support display.
- Adjacent tests inherit this configuration through lit's per-directory config loading.

## Risks
- Pretty-printer expectations can become stale when LLVM/MLIR container internals change.

## Test/Build Signals
- No explicit RUN line in this file; it is validated through parent lit configuration or a companion harness.
