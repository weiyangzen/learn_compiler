# Research: sources/llvm-project/libc/utils/docgen/dirent.yaml

## Purpose
- Docgen metadata for the `dirent.h` header, listing standardized functions and/or macros and the C/POSIX references used to render libc implementation-status documentation.

## Important APIs/Data Structures
- macros: 12 entries
- functions: 12 entries
- Representative entries: macro `DT_BLK`, macro `DT_CHR`, macro `DT_DIR`, macro `DT_FIFO`, macro `DT_LNK`, macro `DT_REG`, macro `DT_SOCK`, macro `DT_UNKNOWN`, macro `DT_MQ`, macro `DT_SEM`, macro `DT_SHM`, macro `DT_TMO`, function `alphasort`, function `closedir`, function `dirfd`, function `fdopendir`, function `opendir`, function `posix_getdents`, function `readdir`, function `readdir_r`, function `rewinddir`, function `scandir`, function `seekdir`, function `telldir`.
- Metadata keys used: `in-latest-posix`.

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
- Parsed sections: 12 functions, 12 macros; file length: 51 lines.
