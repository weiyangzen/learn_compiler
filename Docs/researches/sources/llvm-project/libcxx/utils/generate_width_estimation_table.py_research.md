# Research: sources/llvm-project/libcxx/utils/generate_width_estimation_table.py

## Purpose
This generator builds a compact Unicode width-estimation table for libc++ formatting, based on East Asian Width data plus hardcoded ranges required by `[format.string.std]/12`.

## Important APIs and Data Structures
`PropertyRange` stores parsed Unicode ranges and property names. `Entry` stores a packed lower bound and offset. `filterProperty()` keeps East Asian Width `W` and `F` ranges plus Yijing, Miscellaneous Symbols and Pictographs, and Supplemental Symbols and Pictographs ranges. `parsePropertyLine()`, `compactPropertyRanges()`, `property_ranges_to_table()`, and `generate_cpp_data()` implement the pipeline.

## Control Flow
`generate_data_tables()` reads `utils/data/unicode/EastAsianWidth.txt`, parses ranges, filters relevant ranges, validates that required hardcoded ranges are fully covered, compacts overlapping or adjacent ranges, and emits a generated header. `property_ranges_to_table()` asserts non-overlap after compaction, asserts upper bounds fit below `0x3FFFF`, and splits long ranges into chunks that fit the 14-bit offset field. The command-line entry optionally redirects stdout to a destination file.

## Dependencies
The script uses Python `re`, `Path`, `StringIO`, `dataclass`, `Optional`, and `sys`. Generated C++ depends on libc++ internal headers, `std::upper_bound`, and C++20 format support.

## Integration Points
The generated header defines `std::__width_estimation_table::__entries`, `__table_upper_bound`, and `__estimated_width(char32_t)`. This is used by formatting code to estimate display width of Unicode code points.

## Risks
The compact encoding relies on the maximum relevant code point staying within 18 significant bits. Unicode data format changes or new required ranges can break parsing or assertions. The hardcoded range validation is exhaustive over each code point and can become slow if ranges expand significantly. Stale generated data changes formatting behavior for Unicode width-sensitive output.

## Test/Build Signals
A clean generator run and deterministic generated header are the first signals. C++20 `<format>` build coverage and formatting tests for wide/fullwidth code points provide functional validation. Assertion failures during generation indicate invalid range overlap, missing hardcoded coverage, or encoding overflow.
