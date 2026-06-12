# Research: sources/libtool/build-aux/no-bogus-m4-defines

## Purpose
This script detects accidental insertion of stale installed libtool macro definitions into the project’s generated `aclocal.m4` files, a mismatch that can happen when `aclocal` pulls macros from a different libtool version than the source tree.

## Important APIs/data structures
- Sources `funclib.sh` for helpers such as `func_append` and `func_error`.
- Sources `extract-trace` for GNU M4 detection support and the `$require_gnu_m4` hook.
- `bogus_macros`: space-delimited macro names to detect (`LT_INIT`, `AC_PROG_LIBTOOL`, `AM_PROG_LIBTOOL`).
- `bogus_macros_grep`: dynamically constructed `sed` print program used after M4 expansion.

## Control flow
The script loads helper libraries relative to its own path, requires GNU M4, and builds a `sed` script that prints any traced bogus macro names. It feeds a harmless `pushdef` workaround plus `aclocal.m4` and `libltdl/aclocal.m4` through `m4`, then scans the result for the target macro names. If any appear in the expansion output, it emits an error per macro and returns failure; otherwise it exits successfully.

## Dependencies
- GNU M4 is mandatory.
- Helper scripts `funclib.sh` and `extract-trace` must exist alongside this file.
- Generated inputs `aclocal.m4` and `libltdl/aclocal.m4`.

## Integration points
- Invoked by `make dist` and by `./bootstrap` via `bootstrap.conf`, according to the file header.
- Acts as a build hygiene guard around autotools regeneration.

## Risks
- Assumes the relevant macro contamination can be surfaced by the simple M4 pass used here; more subtle incompatibilities may go undetected.
- Hard-codes the macro list, so new problematic aliases would need manual addition.
- Depends on local file layout and relative sourcing.

## Test/build signals
- A zero exit means no bogus definitions were observed in the checked `aclocal.m4` inputs.
- Non-zero exit with explicit macro diagnostics is a release/bootstrap blocker intended to stop distribution of mismatched autotools state.
