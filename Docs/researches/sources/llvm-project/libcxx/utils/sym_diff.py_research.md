# Research: sources/llvm-project/libcxx/utils/sym_diff.py

## Purpose
Compares old and new libc++ symbol lists or libraries and reports added, removed, or changed symbols, optionally enforcing ABI stability.

## Important APIs/Data Structures
The CLI accepts filtering/reporting flags and two symbol inputs. It delegates symbol loading to `libcxx.sym_check.util.extract_or_load`, optional filtering to `filter_stdlib_symbols`, comparison to `diff.diff`, and rendering to `diff.report_diff`.

## Control Flow
Inputs are loaded, optionally filtered to stdlib symbols, then the new list is scanned for defined symbols containing ABI-tag marker `B`. Differences are computed, `--removed-only` clears additions, a report is printed or written, and exit status is based on ABI breakage or strict difference mode.

## Dependencies
Uses Python `argparse`, `sys`, and libc++ `sym_check` modules. It depends on the symbol-list schema used by those modules.

## Integration Points
Part of libc++ ABI checking and release validation. Blacklist files in `symcheck-blacklists` suppress known uninteresting symbol categories.

## Risks
The ABI-tag check is a coarse substring test on defined symbol names. Exit behavior distinguishes breaking changes from any change only when `--strict` is set.

## Test/Build Signals
Non-zero exit indicates a breaking symbol diff, a strict diff, or a forbidden ABI tag. Report text is the primary diagnostic artifact.
