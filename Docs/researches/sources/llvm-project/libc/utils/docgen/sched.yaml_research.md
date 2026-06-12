# Research: sources/llvm-project/libc/utils/docgen/sched.yaml

## Purpose
- Docgen metadata for the `sched.h` header, listing standardized functions and/or macros and the C/POSIX references used to render libc implementation-status documentation.

## Important APIs/Data Structures
- macros: 4 entries
- functions: 8 entries
- Representative entries: macro `SCHED_FIFO`, macro `SCHED_OTHER`, macro `SCHED_RR`, macro `SCHED_SPORADIC`, function `sched_get_priority_max`, function `sched_get_priority_min`, function `sched_getparam`, function `sched_getscheduler`, function `sched_rr_get_interval`, function `sched_setparam`, function `sched_setscheduler`, function `sched_yield`.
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
- Parsed sections: 8 functions, 4 macros; file length: 27 lines.
