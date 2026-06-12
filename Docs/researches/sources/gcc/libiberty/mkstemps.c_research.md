# Research: sources/gcc/libiberty/mkstemps.c

## Purpose
Implements `mkstemps`, creating a unique temporary file from a template that preserves a caller-specified suffix.

## Important APIs/Data Structures
Exports `mkstemps(char *pattern, int suffix_len)`. Internal state includes a static `value` seed and the base-62 alphabet used to fill the six `X` characters.

## Control Flow
The function validates the template shape, derives a starting pseudo-random value from time and PID when available, repeatedly substitutes six base-62 characters, and attempts `open(..., O_CREAT|O_EXCL)` until it succeeds or hits a fatal error/`TMP_MAX` attempts. On total failure it clears `pattern[0]`.

## Dependencies
Depends on `open`, `gettimeofday`, `getpid`, `errno`, and standard headers. It also uses `O_BINARY` where needed for Windows-like hosts.

## Integration Points
This is the creation primitive used by `make-temp-file.c` and other callers that need atomic temp-file creation with suffix preservation.

## Risks
The randomness is only collision-avoidance quality, not security-grade unpredictability. Mutating `pattern` to the empty string on failure is a nonstandard side effect callers need to know about.

## Test/Build Signals
No self-tests are embedded. Important validation includes suffix preservation, collision retries, and failure behavior on unwritable directories.
