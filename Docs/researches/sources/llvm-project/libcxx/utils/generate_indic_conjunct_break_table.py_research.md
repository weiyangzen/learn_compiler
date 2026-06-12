# Research: sources/llvm-project/libcxx/utils/generate_indic_conjunct_break_table.py

## Purpose
This generator converts Unicode Indic Conjunct Break ranges from `DerivedCoreProperties.txt` into a compact C++ table used by libc++ `<format>` Unicode handling.

## Important APIs and Data Structures
`PropertyRange` stores a Unicode range and property string. `Entry` stores a packed lower bound, range offset, and property index. `LINE_REGEX` recognizes lines with `InCB` properties. `parsePropertyLine()`, `compactPropertyRanges()`, `property_ranges_to_table()`, and `generate_cpp_data()` are the main transformation APIs. C++ output is assembled from enum, data-array, and full-header templates.

## Control Flow
`generate_data_tables()` opens `utils/data/unicode/DerivedCoreProperties.txt`, parses matching `InCB` lines, compacts adjacent ranges with identical properties, and emits packed table data. `property_ranges_to_table()` sorts by lower bound, asserts no overlaps, maps property strings to enum ordinals, and splits ranges longer than 512 code points because only 9 bits are available for offset. The `__main__` block optionally redirects stdout to a requested file and prints the generated header.

## Dependencies
The script uses Python `re`, `Path`, `StringIO`, `dataclass`, `Optional`, and `sys`. It depends on the local Unicode data file under `utils/data/unicode`. Generated C++ depends on libc++ internals such as `<__algorithm/upper_bound.h>`, `<__config>`, `<__iterator/access.h>`, `<cstdint>`, and `_LIBCPP_STD_VER >= 20`.

## Integration Points
The generated header declares `std::__indic_conjunct_break::__property`, `__entries`, and `__get_property()`. That namespace is consumed by libc++ formatting code that needs grapheme/Unicode property classification.

## Risks
The regex is specific to the expected Unicode file format and `InCB` field spelling. The table packing assumes fewer than four property values and at most 512 code points per packed range chunk. Assertions catch overlap and encoding violations only when the generator is run. The template comments mention `DerivedCoreProperties.txt`; stale Unicode data would silently preserve old behavior.

## Test/Build Signals
A generator run should produce a deterministic header. Build coverage comes from compiling libc++ `<format>` in C++20 or later. Runtime or conformance signals come from Unicode formatting tests that exercise Indic conjunct break classification.
