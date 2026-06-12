# Research: sources/llvm-project/libc/utils/docgen/sys/mman.yaml

## Purpose
- Docgen metadata for the `sys/mman.h` header, listing standardized functions and/or macros and the C/POSIX references used to render libc implementation-status documentation.

## Important APIs/Data Structures
- macros: 23 entries
- functions: 14 entries
- Representative entries: macro `MAP_ANON`, macro `MAP_ANONYMOUS`, macro `MAP_FAILED`, macro `MAP_FIXED`, macro `MAP_PRIVATE`, macro `MAP_SHARED`, macro `MCL_CURRENT`, macro `MCL_FUTURE`, macro `MS_ASYNC`, macro `MS_INVALIDATE`, macro `MS_SYNC`, macro `POSIX_MADV_DONTNEED`, function `mlock`, function `mlockall`, function `mmap`, function `mprotect`, function `msync`, function `munlock`, function `munlockall`, function `munmap`, function `posix_madvise`, function `posix_mem_offset`, function `posix_typed_mem_get_info`, function `posix_typed_mem_open`.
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
- Parsed sections: 14 functions, 23 macros; file length: 77 lines.
