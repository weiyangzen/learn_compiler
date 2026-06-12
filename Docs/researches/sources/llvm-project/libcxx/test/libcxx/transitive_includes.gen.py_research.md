# Research: sources/llvm-project/libcxx/test/libcxx/transitive_includes.gen.py

## Purpose
Generates libc++ lit tests that guard public C++ header transitive includes, and can optionally regenerate the expected CSV data.

## Important APIs/Data Structures
Python `sys`, `re`, `libcxx.header_information.public_headers`, `lit_header_restrictions`, and generated lit `RUN` lines using compiler `--trace-includes`.

## Control Flow
With `regenerate_expected_results` false, the script prints one generated `.sh.cpp` test per public non-C-compatibility header. With it true, it prints commands that compile each header with trace-includes and writes expected CSV files per language mode.

## Dependencies
Requires the libc++ utils directory as `argv[1]`, Clang trace-includes support, awk, diff, and the companion `transitive_includes/to_csv.py` parser.

## Integration Points
Connects libc++ header metadata to generated lit coverage so accidental transitive public include removals are caught in CI.

## Risks
Generated tests are sensitive to modules, GCC support, disabled transitive includes, and platform header behavior. The script intentionally ignores C compatibility headers.

## Test/Build Signals
Lit `RUN` lines disable modules and GCC, and compare expected CSV rows against actual traced includes. Success means each header's transitive public include set matches the stored baseline.
