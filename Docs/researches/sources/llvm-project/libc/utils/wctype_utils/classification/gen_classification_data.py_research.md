# Research: sources/llvm-project/libc/utils/wctype_utils/classification/gen_classification_data.py

## Purpose
Builds Unicode wide-character classification lookup tables for libc C.UTF-8 behavior from UnicodeData-style input.

## Important APIs/Data Structures
- Classes: `PropertyFlag`, `UnicodeEntry`, `StagedLookupTable`.
- Functions: `read_unicode_data`, `handle_ranges`, `get_props`, `handle_special_cases`, `parse_unicode_data`, `build_lookup_tables`, `generate_code`.
- Module dependencies/imports: `enum`, `dataclasses`, `collections`, `sys`, `dataclasses`.

## Control Flow
The parser reads codepoint/category entries, maps categories to `PropertyFlag` bits, expands `<First>/<Last>` ranges, patches ASCII whitespace/blank cases, compresses properties into two-level tables, and writes generated C++ header/source files under the LLVM project root.

## Dependencies
- Python imports: `enum`, `dataclasses`, `collections`, `sys`, `dataclasses`.

## Integration Points
- Integrates with generated libc `src/__support/wctype` data and the top-level `wctype_utils/gen.py` driver.

## Risks
Unicode category policy is encoded in Python and mirrored in generated C++; changing `PropertyFlag` requires synchronized generated enum updates. Output paths are hard-coded relative to the provided project root.

## Test/Build Signals
- Signals include running the wctype generator on UnicodeData input and compiling/tests for generated wide-character classification/conversion support.
