# Research: sources/llvm-project/libc/utils/docgen/uchar.yaml

## Purpose
- Docgen metadata for the `uchar.h` header, listing standardized functions and/or macros and the C/POSIX references used to render libc implementation-status documentation.

## Important APIs/Data Structures
- macros: 1 entries
- functions: 6 entries
- Representative entries: macro `__STDC_VERSION_UCHAR_H__`, function `c16rtomb`, function `c32rtomb`, function `c8rtomb`, function `mbrtoc16`, function `mbrtoc32`, function `mbrtoc8`
- Metadata keys used: `c-definition`, `in-latest-posix`.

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
- Parsed sections: 6 functions, 1 macros; file length: 21 lines.
