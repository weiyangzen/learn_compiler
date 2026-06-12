# Research: sources/icecream/services/tempfile.c

## Purpose
`tempfile.c` creates secure temporary files and directories under `/tmp` for intermediate compiler artifacts.

## Important APIs/Data Structures
- `dcc_make_tmpnam()` creates a unique file path, opens it with `O_CREAT|O_EXCL`, closes it, and returns the allocated path string.
- `dcc_make_tmpdir()` uses `mkdtemp()` to create a unique directory and returns the allocated path string.
- Both functions use `dcc_exitcode` values from `exitcode.h` for error reporting.

## Control Flow
- `dcc_make_tmpnam()` assembles a candidate name from prefix, PID, and time-derived randomness, retries on collision-like errors, and stops after one million attempts.
- `dcc_make_tmpdir()` builds a `mkdtemp()` template, retries on selected filesystem errors, and likewise caps retries.
- Both functions allocate the returned string; ownership passes to the caller.

## Dependencies
- `config.h`, POSIX file APIs, `mkdtemp`, and time functions.
- `tempfile.h` declarations and `exitcode.h` status codes.

## Integration Points
- Compiler wrapper or daemon code can use these helpers to allocate temporary output locations with predictable permissions.
- The functions are C-callable, making them usable from both C and C++ parts of the service layer.

## Risks
- Randomness is time/PID based rather than cryptographically strong, though `O_EXCL` and `mkdtemp()` mitigate collision attacks.
- Memory ownership is manual; callers must free returned paths.
- All paths are rooted in `/tmp`, so alternate temp roots are not configurable here.

## Test/Build Signals
- No dedicated tests are listed in the subset.
- Build depends on standard Unix temp-file APIs and the presence of `_PATH_TMP` or its fallback.
