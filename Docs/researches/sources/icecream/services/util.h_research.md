# Research: sources/icecream/services/util.h

## Purpose
`util.h` declares a grab-bag of small helpers used across the service layer for compiler naming, subprocess capture, `poll` result handling, and feature-flag rendering.

## Important APIs/Data Structures
- Compiler/path helpers: `find_basename()`, `find_prefix()`, `is_c_compiler()`, `is_cpp_compiler()`, `get_c_compiler()`, `get_cpp_compiler()`.
- Subprocess helpers: `read_command_output()` and `read_command_line()`.
- `ignore_result()` suppresses unused-result warnings in a typed way.
- `pollfd_is_set()` inspects a `std::vector<pollfd>`.
- `supported_features_to_string()` renders protocol feature bits.

## Control Flow
- The header itself is declarative except for the inline `ignore_result()` template.

## Dependencies
- `std::string`, `std::vector`, `<poll.h>`, and `<unistd.h>`.

## Integration Points
- The compiler helpers complement `CompileJob` and `CompileFileMsg` handling in `job.*` and `comm.cpp`.
- Feature rendering depends on constants declared in `comm.h`.
- Subprocess helpers align with the logging lifecycle because `util.cpp` flushes logs before forking.

## Risks
- This header spans unrelated concerns, so it is easy for the file to keep accumulating miscellaneous helpers.
- Function names are generic enough that include collisions are possible in a larger codebase.

## Test/Build Signals
- The main signal is broad inclusion across service code.
- No listed direct tests target the declarations themselves.
