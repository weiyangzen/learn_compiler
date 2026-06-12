# Research: sources/llvm-project/libc/utils/docgen/locale.yaml

## Purpose
- Docgen metadata for the `locale.h` header, listing standardized functions and/or macros and the C/POSIX references used to render libc implementation-status documentation.

## Important APIs/Data Structures
- macros: 6 entries
- functions: 7 entries
- Representative entries: macro `LC_ALL`, macro `LC_COLLATE`, macro `LC_CTYPE`, macro `LC_MONETARY`, macro `LC_NUMERIC`, macro `LC_TIME`, function `duplocale`, function `freelocale`, function `getlocalename_l`, function `localeconv`, function `newlocale`, function `setlocale`, function `uselocale`.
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
- Parsed sections: 7 functions, 6 macros; file length: 37 lines.
