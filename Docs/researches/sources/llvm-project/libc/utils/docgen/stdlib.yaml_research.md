# Research: sources/llvm-project/libc/utils/docgen/stdlib.yaml

## Purpose
- Docgen metadata for the `stdlib.h` header, listing standardized functions and/or macros and the C/POSIX references used to render libc implementation-status documentation.

## Important APIs/Data Structures
- macros: 5 entries
- functions: 51 entries
- Representative entries: macro `EXIT_FAILURE`, macro `EXIT_SUCCESS`, macro `MB_CUR_MAX`, macro `RAND_MAX`, macro `__STDC_VERSION_STDLIB_H__`, function `_Exit`, function `abort`, function `abs`, function `aligned_alloc`, function `at_quick_exit`, function `atexit`, function `atof`, function `atoi`, function `atol`, function `atoll`, function `bsearch`, function `calloc`.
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
- Parsed sections: 51 functions, 5 macros; file length: 158 lines.
