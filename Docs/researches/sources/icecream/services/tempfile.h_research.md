# Research: sources/icecream/services/tempfile.h

## Purpose
`tempfile.h` publishes the C-compatible API for creating temporary files and directories.

## Important APIs/Data Structures
- `dcc_make_tmpnam(const char *prefix, const char *suffix, char **name_ret, int relative)`.
- `dcc_make_tmpdir(char **name_ret)`.
- `extern "C"` guards make the functions callable from C++ code.

## Control Flow
- The header itself is declarative only; implementation details live in `tempfile.c`.

## Dependencies
- None besides consumer includes and the linked implementation.

## Integration Points
- Any compiler-wrapper or daemon code needing temp paths can depend on this small API surface.

## Risks
- The API exposes raw ownership through `char **`, so misuse can leak memory or confuse callers about lifetime.

## Test/Build Signals
- The main signal is clean mixed-language linkage with `tempfile.c`.
- No listed direct test file targets it.
