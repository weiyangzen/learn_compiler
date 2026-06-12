# Research: sources/llvm-project/libc/utils/wctype_utils/gen.py

## Purpose
Top-level wctype utility generator that coordinates Unicode conversion and classification data generation.

## Important APIs/Data Structures
- Classes: None visible in this file.
- Functions: `write_wctype_conversion_data`, `write_wctype_classification_data`, `main`.
- Module dependencies/imports: `conversion.gen_conversion_data`, `conversion.hex_writer`, `classification.gen_classification_data`, `sys`, `sys`.

## Control Flow
CLI arguments provide the LLVM project root and UnicodeData input. The script extracts uppercase/lowercase maps, writes conversion data, parses classification properties, builds staged lookup tables, and writes generated C++ files.

## Dependencies
- Python imports: `conversion.gen_conversion_data`, `conversion.hex_writer`, `classification.gen_classification_data`, `sys`, `sys`.

## Integration Points
- Integrates with generated libc `src/__support/wctype` data and the top-level `wctype_utils/gen.py` driver.

## Risks
The generator performs direct file writes into the source tree and exits on argument errors. Regeneration must use a UnicodeData file compatible with the two helper parsers.

## Test/Build Signals
- Signals include running the wctype generator on UnicodeData input and compiling/tests for generated wide-character classification/conversion support.
