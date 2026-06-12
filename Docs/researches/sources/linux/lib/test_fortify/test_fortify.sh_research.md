# Research: sources/linux/lib/test_fortify/test_fortify.sh

## Purpose
- Runs one fortify negative compile test and writes a normalized log indicating whether the expected fortify checker was observed.

## Important APIs/Data Structures
- Arguments are input source, output log path, `nm` path, and the compiler command with C flags.
- `FILE`, `FUNC`, and `WANT` are derived from the input filename; `WANT` becomes the expected fortify symbol such as `__write_overflow_field`.
- `TMP` stores compiler stderr or symbol output before it is appended to the final log.

## Control Flow
- The script compiles the input with `-Werror` and captures stderr.
- If compilation succeeds, it checks the object with `nm` for an unresolved expected fortify symbol.
- If compilation fails, it greps stderr for an error mentioning the expected checker.
- It writes either an `ok:` line or a `warning:` line to the output log, then appends the captured details.

## Dependencies
- Depends on POSIX shell, compiler, `nm`, `grep`, `tee`, and Kbuild-provided flags.
- Sets `LANG=C` to keep compiler diagnostic matching stable across locales.

## Integration Points
- Called from `test_fortify/Makefile` once per fortify case.
- Provides compiler-agnostic matching for both GCC attribute-warning diagnostics and Clang warning-attribute diagnostics.

## Risks
- The filename convention is part of the test contract; a wrong prefix makes the script expect the wrong symbol.
- The regex intentionally tolerates quote style, but major compiler diagnostic format changes can still cause false failures.
- A successful compile with an unrelated unresolved symbol is not enough; the exact expected symbol must appear.

## Test/Build Signals
- Passing signal is an output log beginning with `ok: unsafe ... usage correctly detected`.
- Failure signal is a `warning:` line naming the missing warning or unresolved symbol.
