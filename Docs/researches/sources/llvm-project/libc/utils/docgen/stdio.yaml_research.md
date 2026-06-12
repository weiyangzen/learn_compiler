# Research: sources/llvm-project/libc/utils/docgen/stdio.yaml

## Purpose
- Docgen metadata for the `stdio.h` header, listing standardized functions and/or macros and the C/POSIX references used to render libc implementation-status documentation.

## Important APIs/Data Structures
- macros: 18 entries
- functions: 64 entries
- Representative entries: macro `__STDC_VERSION_STDIO_H__`, macro `_IOFBF`, macro `_IOLBF`, macro `_IONBF`, macro `BUFSIZ`, macro `EOF`, macro `FOPEN_MAX`, macro `FILENAME_MAX`, macro `_PRINTF_NAN_LEN_MAX`, macro `L_tmpnam`, macro `L_ctermid`, macro `SEEK_CUR`, function `remove`, function `rename`, function `tmpfile`, function `tmpnam`, function `fclose`, function `fflush`, function `fopen`, function `freopen`, function `setbuf`, function `setvbuf`, function `fprintf`, function `fscanf`.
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
- Parsed sections: 64 functions, 18 macros; file length: 226 lines.
