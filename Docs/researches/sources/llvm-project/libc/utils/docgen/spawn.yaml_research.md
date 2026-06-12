# Research: sources/llvm-project/libc/utils/docgen/spawn.yaml

## Purpose
- Docgen metadata for the `spawn.h` header, listing standardized functions and/or macros and the C/POSIX references used to render libc implementation-status documentation.

## Important APIs/Data Structures
- macros: 7 entries
- functions: 23 entries
- Representative entries: macro `POSIX_SPAWN_RESETIDS`, macro `POSIX_SPAWN_SETPGROUP`, macro `POSIX_SPAWN_SETSCHEDPARAM`, macro `POSIX_SPAWN_SETSCHEDULER`, macro `POSIX_SPAWN_SETSID`, macro `POSIX_SPAWN_SETSIGDEF`, macro `POSIX_SPAWN_SETSIGMASK`, function `posix_spawn`, function `posix_spawn_file_actions_addchdir`, function `posix_spawn_file_actions_addclose`, function `posix_spawn_file_actions_adddup2`, function `posix_spawn_file_actions_addfchdir`, function `posix_spawn_file_actions_addopen`, function `posix_spawn_file_actions_destroy`, function `posix_spawn_file_actions_init`, function `posix_spawnattr_destroy`, function `posix_spawnattr_getflags`, function `posix_spawnattr_getpgroup`, function `posix_spawnattr_getschedparam`.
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
- Parsed sections: 23 functions, 7 macros; file length: 63 lines.
