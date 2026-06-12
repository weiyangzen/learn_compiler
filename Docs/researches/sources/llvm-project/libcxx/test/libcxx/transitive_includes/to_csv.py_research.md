# Research: sources/llvm-project/libcxx/test/libcxx/transitive_includes/to_csv.py

## Purpose
Converts compiler `--trace-includes` output into libc++ transitive include CSV rows.

## Important APIs/Data Structures
`parse_line`, `make_cxx_v1_relative`, `parse_file`, `print_csv`, `argparse`, `itertools.groupby`, and `libcxx.header_information.Header`.

## Control Flow
The parser reads trace lines, derives nesting level from leading dots, filters for paths under `c++/vN`, remembers the level-1 includer, records deeper includees, then prints sorted unique public non-C-compatibility include pairs.

## Dependencies
Uses Python standard library modules plus libc++ `Header` metadata loaded from `utils`. Inputs must come from Clang with `-fshow-skipped-includes`.

## Integration Points
Used by `transitive_includes.gen.py` lit tests to normalize platform paths and compare actual transitive includes to expected CSV files.

## Risks
Path matching has explicit Windows separator handling but depends on compiler trace format. Malformed lines raise `ValueError`.

## Test/Build Signals
Command-line success emits rows of `<includer> <includee>`. Test failures usually indicate changed includes, trace format changes, or missing skipped-include data.
