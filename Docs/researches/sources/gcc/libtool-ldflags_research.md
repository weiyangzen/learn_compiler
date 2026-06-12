# Research: sources/gcc/libtool-ldflags

## Purpose
Shell utility that rewrites ordinary `LDFLAGS` into a libtool-safe argument string. Its main job is preserving compiler-driver options that libtool would otherwise misclassify as linker options and re-emit with `-Wl,`.

## Important APIs/data structures
- Shell variables `result` and `prev_arg`.
- Main `for arg` loop over command-line arguments.
- Case handling for compiler-ish options matching `-f*`, `--*`, `-static-lib*`, `-shared-lib*`, `-B*`.
- Single-quote escaping pipeline using a generated `sed` script.

## Control flow
- Iterates over each incoming argument.
- For option classes libtool tends to mis-handle, prepends `-Xcompiler` unless the previous argument already supplied `-Xpreprocessor`, `-Xcompiler`, or `-Xlinker`.
- Re-quotes every argument so that shell word splitting at the `$(shell ...)` Makefile boundary preserves the original argument grouping.
- Embedded single quotes are escaped by prepending `X`, running `sed` to strip that prefix and replace internal quotes, then surrounding the final value with single quotes.
- Prints the accumulated transformed argument string at the end.

## Dependencies
- POSIX shell and `sed`.

## Integration points
- Intended for Makefiles via `$(shell libtool-ldflags $(LDFLAGS))`, with the result assigned to something like `LTLDFLAGS`.
- Operates purely as a build-system helper; it does not depend on the C++ testsuite.

## Risks
- Output is a shell-quoted string, so consumers must use it in the expected libtool/Makefile pattern.
- Pattern matching is conservative and may need updates if new compiler-driver options appear that libtool mishandles similarly.
- The quoting logic is subtle; modifications risk breaking arguments containing spaces or quotes.

## Test/build signals
- Standalone build helper script, not compiled code.
- Inline comments explicitly describe the Makefile integration contract and the quoting problem it is solving.
