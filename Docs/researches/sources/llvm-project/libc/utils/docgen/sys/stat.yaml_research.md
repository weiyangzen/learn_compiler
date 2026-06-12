# Research: sources/llvm-project/libc/utils/docgen/sys/stat.yaml

## Purpose
- Docgen metadata for the `sys/stat.h` header, listing standardized functions and/or macros and the C/POSIX references used to render libc implementation-status documentation.

## Important APIs/Data Structures
- macros: 39 entries
- functions: 16 entries
- Representative entries: macro `S_IFMT`, macro `S_IFBLK`, macro `S_IFCHR`, macro `S_IFIFO`, macro `S_IFREG`, macro `S_IFDIR`, macro `S_IFLNK`, macro `S_IFSOCK`, macro `st_atime`, macro `st_ctime`, macro `st_mtime`, macro `UTIME_NOW`, function `chmod`, function `fchmod`, function `fchmodat`, function `fstat`, function `fstatat`, function `futimens`, function `lstat`, function `mkdir`, function `mkdirat`, function `mkfifo`, function `mkfifoat`, function `mknod`.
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
- Parsed sections: 16 functions, 39 macros; file length: 118 lines.
