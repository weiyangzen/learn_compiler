# Research: sources/gcc/libstdc++-v3/scripts/extract_symvers.pl

## Purpose
Implements the Solaris-specific symbol-version extraction path used by `extract_symvers.in`, combining `pvs` and `elfdump` output into a normalized symbol listing compatible with the non-Solaris `readelf` format.

## Important APIs/Data Structures
- Input: shared library path from `@ARGV`.
- Hash tables `%type`, `%version`, and `%size` keyed by symbol name.
- State variable `$basever` capturing the library's base version.
- Two tool streams: `pvs -dsvo` for version metadata and `/usr/bin/elfdump -s -N .dynsym` for symbol-table type/binding details.

## Control Flow
The script first parses `pvs` output line by line, handling weak-version records separately, recording the first version as the base version, and classifying entries as functions or objects based on size and version relationships. It then parses `.dynsym` via `elfdump`, filters local/hidden/undefined symbols, normalizes Solaris type mnemonics to match `readelf`, and reconciles symbol types with the earlier version data. Finally it emits sorted lines, omitting some base-version object details to keep output stable across toolchains.

## Dependencies
Requires Perl plus Solaris `pvs` and `/usr/bin/elfdump`.

## Integration Points
Called only from `extract_symvers.in` on `SunOS`. Its output is designed to match the symbol-baseline format produced by the generic shell script path so downstream consumers can treat both platforms identically.

## Risks
The parser encodes detailed assumptions about Solaris tool output and errors out on unrecognized records, which is good for correctness but brittle across toolchain changes. The reconciliation logic between `pvs` and `elfdump` is subtle and can silently produce mismatched type/version data if either input stream changes unexpectedly.

## Test/Build Signals
The emitted sorted lines with `FUNC:`, `NOTYPE:`, and `OBJECT:` records are the main observable signal. The explicit fatal checks on unexpected `pvs`/`elfdump` lines make parser drift show up as hard failures instead of quiet corruption.
