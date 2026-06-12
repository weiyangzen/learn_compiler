# Research: sources/llvm-project/libc/utils/docgen/fcntl.yaml

## Purpose
- Docgen metadata for the `fcntl.h` header, listing standardized functions and/or macros and the C/POSIX references used to render libc implementation-status documentation.

## Important APIs/Data Structures
- macros: 53 entries
- functions: 6 entries
- Representative entries: macro `AT_EACCESS`, macro `AT_FDCWD`, macro `AT_REMOVEDIR`, macro `AT_SYMLINK_FOLLOW`, macro `AT_SYMLINK_NOFOLLOW`, macro `FD_CLOEXEC`, macro `FD_CLOFORK`, macro `F_DUPFD`, macro `F_DUPFD_CLOEXEC`, macro `F_DUPFD_CLOFORK`, macro `F_GETFD`, macro `F_GETFL`, function `creat`, function `fcntl`, function `open`, function `openat`, function `posix_fadvise`, function `posix_fallocate`.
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
- Parsed sections: 6 functions, 53 macros; file length: 121 lines.
