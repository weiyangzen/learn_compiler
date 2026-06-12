# Research: sources/gcc/zlib/contrib/puff/pufftest.c

## Purpose
Provides a command-line harness around `puff()` that demonstrates the library's intended usage, supports input skipping, optional output emission, and a forced-short-output mode used by the coverage tests.

## Important APIs/data structures
- `bythirds()`: growth heuristic for incremental input-buffer expansion.
- `load()`: reads a named file or `stdin` into a heap buffer, reallocating until EOF.
- `main()`: parses `-w`, `-f`, and numeric skip options, then runs one or two `puff()` passes.
- Uses `SET_BINARY_MODE(stdout)` on DOS/Windows-family platforms to avoid newline translation when writing decompressed bytes.

## Control flow
- Argument parsing accepts at most one filename, optional `-w` for writing output, optional `-f` for forced failure/coverage behavior, and optional `-nnn` to skip bytes before inflation.
- `load()` reads the whole source into memory first so `puff()` can work on a contiguous buffer.
- `main()` validates that input exists and that the skip offset leaves data remaining.
- First `puff()` call uses `dest == NIL` to compute decompressed size and report success/failure.
- If `-w` or `-f` was requested and the first pass succeeded, it allocates an output buffer, optionally halves the size for forced failure mode, runs `puff()` again, and writes resulting bytes to `stdout`.
- Exit status is the raw `puff()` return code, which is why the Makefile can assert specific error paths.

## Dependencies
- Standard C library headers `stdio.h` and `stdlib.h`.
- Local `puff.h`.
- Platform-specific binary-mode headers on DOS/OS2/Windows/Cygwin.

## Integration points
- This is the executable paired with `puff.c` in the contrib build.
- The `contrib/puff/Makefile` uses it for both smoke testing and exhaustive coverage validation.
- Demonstrates the intended two-pass `puff()` integration pattern for external users.

## Risks
- Entire input is loaded into memory, which is simple but unsuitable for very large streams.
- The CLI returns internal `puff()` numeric codes directly, so user-facing diagnostics remain fairly low-level.
- The `-nnn` syntax is terse and positional; malformed option combinations are easy to mistype.

## Test/build signals
- Strongly coupled to `contrib/puff/Makefile`, especially the `cov` target that feeds crafted streams into this program and checks its exit codes.
- Cross-platform binary-mode handling signals that the sample was meant to be usable on Windows as well as Unix-like hosts.
- The code exercises both scan-only and output-producing `puff()` flows, which is useful as an integration reference.
