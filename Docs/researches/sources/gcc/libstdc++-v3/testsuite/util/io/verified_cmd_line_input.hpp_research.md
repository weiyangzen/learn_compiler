# Research: sources/gcc/libstdc++-v3/testsuite/util/io/verified_cmd_line_input.hpp

## Purpose
This header declares the checked command-line parsing helpers used by PBDS tests.

## Important APIs/Data Structures
- Function declarations for `verify_argc`, `verify_prob`, `get_cmd_line_str`, `get_cmd_line_prob`, `get_cmd_line_size`, and `get_cmd_line_bool`.

## Control Flow
- Declaration-only; implementation lives in `verified_cmd_line_input.cc`.

## Dependencies
- Includes `io/illegal_input_error.hpp` and `<string>`.

## Integration Points
- Provides a small parsing API that PBDS test drivers can include without pulling in the implementation details.

## Risks
- The interface exposes raw `argc`/`argv` handling and narrow parsing conventions, so callers must know the expected argument layout exactly.

## Test/Build Signals
- No direct tests.
- Linkage depends on `verified_cmd_line_input.cc` being compiled in.
