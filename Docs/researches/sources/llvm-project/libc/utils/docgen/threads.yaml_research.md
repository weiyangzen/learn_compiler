# Research: sources/llvm-project/libc/utils/docgen/threads.yaml

## Purpose
- Docgen metadata for the `threads.h` header, listing standardized functions and/or macros and the C/POSIX references used to render libc implementation-status documentation.

## Important APIs/Data Structures
- macros: 4 entries
- functions: 25 entries
- Representative entries: macro `ONCE_FLAG_INIT`, macro `TSS_DTOR_ITERATIONS`, macro `__STDC_NO_THREADS__`, macro `thread_local`, function `call_once`, function `cnd_broadcast`, function `cnd_destroy`, function `cnd_init`, function `cnd_signal`, function `cnd_timedwait`, function `cnd_wait`, function `mtx_destroy`, function `mtx_init`, function `mtx_lock`, function `mtx_timedlock`, function `mtx_trylock`.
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
- Parsed sections: 25 functions, 4 macros; file length: 88 lines.
