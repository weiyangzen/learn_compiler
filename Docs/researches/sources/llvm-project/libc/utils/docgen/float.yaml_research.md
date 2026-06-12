# Research: sources/llvm-project/libc/utils/docgen/float.yaml

## Purpose
- Docgen metadata for the `float.h` header, listing standardized functions and/or macros and the C/POSIX references used to render libc implementation-status documentation.

## Important APIs/Data Structures
- macros: 52 entries
- Representative entries: macro `DBL_DECIMAL_DIG`, macro `DBL_DIG`, macro `DBL_EPSILON`, macro `DBL_HAS_SUBNORM`, macro `DBL_IS_IEC_60559`, macro `DBL_MANT_DIG`, macro `DBL_MAX`, macro `DBL_MAX_10_EXP`, macro `DBL_MAX_EXP`, macro `DBL_MIN`, macro `DBL_MIN_10_EXP`, macro `DBL_MIN_EXP`.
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
- Parsed sections: 0 functions, 52 macros; file length: 143 lines.
