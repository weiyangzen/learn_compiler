# Research: sources/gcc/libstdc++-v3/testsuite/util/io/illegal_input_error.hpp

## Purpose
This file defines the testsuite-specific exception used for invalid command-line or file input and provides a throw helper that also works in no-exceptions builds.

## Important APIs/Data Structures
- Exception type `illegal_input_error : public std::exception`.
- Helper `__throw_illegal_input_error()` uses `_GLIBCXX_THROW_OR_ABORT`.

## Control Flow
- There is no stateful logic; callers invoke the helper when detecting invalid input.

## Dependencies
- Includes `<exception>`.
- Relies on `_GLIBCXX_THROW_OR_ABORT` being visible through the surrounding libstdc++ build environment.

## Integration Points
- Used by `verified_cmd_line_input.*` and file-reading helpers such as `text_populate.hpp`.

## Risks
- The exception type carries no message, so debugging invalid-input causes depends on caller-side logging.
- In `-fno-exceptions` configurations the helper aborts instead of throwing.

## Test/Build Signals
- No standalone tests.
- The helper's correctness is reflected in callers either throwing or terminating consistently on bad input.
