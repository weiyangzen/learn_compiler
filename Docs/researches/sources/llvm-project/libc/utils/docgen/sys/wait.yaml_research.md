# Research: sources/llvm-project/libc/utils/docgen/sys/wait.yaml

## Purpose
- Docgen metadata for the `sys/wait.h` header, listing standardized functions and/or macros and the C/POSIX references used to render libc implementation-status documentation.

## Important APIs/Data Structures
- macros: 14 entries
- functions: 3 entries
- Representative entries: macro `WCONTINUED`, macro `WEXITED`, macro `WEXITSTATUS`, macro `WIFCONTINUED`, macro `WIFEXITED`, macro `WIFSIGNALED`, macro `WIFSTOPPED`, macro `WNOHANG`, macro `WNOWAIT`, macro `WSTOPPED`, macro `WSTOPSIG`, macro `WTERMSIG`, function `wait`, function `waitid`, function `waitpid`.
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
- Parsed sections: 3 functions, 14 macros; file length: 37 lines.
