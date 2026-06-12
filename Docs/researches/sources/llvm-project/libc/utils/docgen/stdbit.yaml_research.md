# Research: sources/llvm-project/libc/utils/docgen/stdbit.yaml

## Purpose
- Docgen metadata for the `stdbit.h` header, listing standardized functions and/or macros and the C/POSIX references used to render libc implementation-status documentation.

## Important APIs/Data Structures
- macros: 18 entries
- functions: 70 entries
- Representative entries: macro `__STDC_ENDIAN_BIG__`, macro `__STDC_ENDIAN_LITTLE__`, macro `__STDC_ENDIAN_NATIVE__`, macro `__STDC_VERSION_STDBIT_H__`, macro `stdc_bit_ceil`, macro `stdc_bit_floor`, macro `stdc_bit_width`, macro `stdc_count_ones`, macro `stdc_count_zeros`, macro `stdc_first_leading_one`, macro `stdc_first_leading_zero`, macro `stdc_first_trailing_one`, function `stdc_bit_ceil_uc`, function `stdc_bit_ceil_ui`, function `stdc_bit_ceil_ul`, function `stdc_bit_ceil_ull`, function `stdc_bit_ceil_us`, function `stdc_bit_floor_uc`, function `stdc_bit_floor_ui`, function `stdc_bit_floor_ul`, function `stdc_bit_floor_ull`, function `stdc_bit_floor_us`, function `stdc_bit_width_uc`, function `stdc_bit_width_ui`.
- Metadata keys used: `c-definition`.

## Control Flow
- `docgen.py` loads this YAML, validates that each listed item carries at least one recognized standard/reference key, then emits RST tables sorted by item name.

## Dependencies
- Depends on the schema consumed by `sources/llvm-project/libc/utils/docgen/docgen.py`.
- Implementation status is resolved by `Header` helpers against function implementation directories and macro definition files when docgen runs.

## Integration Points
- Integrated as one selectable header input for the docgen command-line choice list; the generated RST contributes to libc header status documentation.

## Risks
- YAML syntax or indentation errors will break `yaml.safe_load` or misclassify entries.
- Missing required reference keys trigger `DocgenAPIFormatError` in `check_api`.
- Duplicate macro/function names can be collapsed by YAML parsing before docgen sees them.

## Test/Build Signals
- Parsed sections: 70 functions, 18 macros; file length: 179 lines.
