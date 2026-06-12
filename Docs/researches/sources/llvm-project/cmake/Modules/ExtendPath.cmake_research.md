# Research: sources/llvm-project/cmake/Modules/ExtendPath.cmake

## Purpose
This module defines `extend_path`, a small path-composition helper that joins a base path and segment while allowing an absolute segment to override the base with a warning.

## Important APIs/data structures
- Function: `extend_path(joined_path base_path current_segment)`.
- Uses `IS_ABSOLUTE` and `message(WARNING ...)`.
- Returns the computed path through `PARENT_SCOPE`.

## Control flow
- Empty segment returns the base path.
- Empty base returns the current segment, preserving relative paths without adding leading slashes.
- Absolute current segment emits a warning and becomes the full result.
- Otherwise the result is `base_path/current_segment`.

## Dependencies
- Depends only on standard CMake path predicates and variable scoping.

## Integration points
- Useful in install/configuration code that composes user-provided relative subdirectories while still tolerating absolute overrides.
- The warning communicates when a user-supplied absolute path ignores the configured base.

## Risks
- The helper performs string concatenation, not path normalization; redundant separators or `..` are preserved.
- Absolute-path override can be intentional or accidental; downstream code must decide whether warning-only behavior is sufficient.
- Callers must pass the output variable name, not a dereferenced value.

## Test/build signals
- Configure signal: callers receive the expected joined path and see a warning for absolute overrides.
- Build signal: install or generated config paths land under the expected directories.
