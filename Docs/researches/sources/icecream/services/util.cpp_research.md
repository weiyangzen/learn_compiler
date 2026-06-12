# Research: sources/icecream/services/util.cpp

## Purpose
`util.cpp` collects small service helpers: compiler-name classification and conversion, subprocess output capture, `pollfd` status inspection, and human-readable formatting of node feature flags.

## Important APIs/Data Structures
- Path/name helpers: `find_basename()` and `find_prefix()`.
- Compiler helpers: `is_c_compiler()`, `is_cpp_compiler()`, `get_c_compiler()`, `get_cpp_compiler()`.
- Subprocess helpers: `read_command_output()` and `read_command_line()`.
- Event helper: `pollfd_is_set()`.
- Feature formatter: `supported_features_to_string()`.

## Control Flow
- Compiler detection is string-based and intentionally limited to `cc/c++`, `gcc/g++`, and `clang/clang++` naming patterns.
- `read_command_output()` flushes logs, forks, redirects one chosen output FD into a pipe, waits for completion, and returns captured bytes only on zero exit status.
- `read_command_line()` trims one trailing newline from the captured output.
- `pollfd_is_set()` scans a vector for a given FD and can optionally treat hangup/error bits as positive matches.

## Dependencies
- `comm.h` for node feature flag constants.
- `logging.h` for fork/exec/pipe diagnostics and `flush_debug()`.
- `exitcode.h` for child-status normalization.
- POSIX `fork`, `execvp`, `pipe`, `waitpid`, and `read`.

## Integration Points
- Service code can translate between `gcc` and `g++` style tool names before remote execution.
- Feature formatting must stay aligned with the node-feature constants in `comm.h`.
- Any wrapper code that probes external tools can reuse the subprocess capture helpers.

## Risks
- `read_command_line()` assumes non-empty output and will index past the end on an empty string.
- The child branch returns a C++ `string` after closing stdio, but on failure it eventually `_exit`s; that path is awkward and easy to break.
- Compiler-name parsing is heuristic and can mis-handle unusual wrapper names.

## Test/Build Signals
- No direct tests in the listed subset target these helpers.
- Build depends on Unix process-control APIs and on `comm.h` remaining the source of truth for feature bits.
