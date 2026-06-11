# Research: sources/llvm-project/clang/lib/Headers/limits.h

Source group: `group-004936-0e50148c3614`
Grouped report: `Docs/researches/groups/group-004936-0e50148c3614_research.md`

## `sources/llvm-project/clang/lib/Headers/limits.h`
Purpose: Clang-provided `<limits.h>` wrapper that normalizes integer limit macros around compiler predefined constants while still allowing hosted platforms to contribute system/POSIX additions.

- Important symbols/config: guards around `__MVS__`, `_GCC_LIMITS_H_`, and hosted inclusion of the next system `<limits.h>`. It undefines many incoming macros and rebuilds them from compiler predefined values such as `__INT_MAX__`, `__LONG_WIDTH__`, and `__CHAR_BIT__`. C23 width macros are added when `__STDC_VERSION__ >= 202311L`.
- Dependencies: compiler predefined macros and optional `#include_next <limits.h>`.
- Integration role: provides the canonical numeric-limit macros used by C/C++ code while insulating Clang from system header inconsistencies. It also exposes GNU/Bionic `LONG_LONG_*` extensions under the expected conditions.
- Risks: host/system macros are deliberately overridden, so correctness depends on Clang predefined values matching the actual target ABI. `MB_LEN_MAX` is hard-set to `1` if absent, which is conservative but notable.
- Study notes: the file is mostly policy about precedence and standards-version feature exposure, not algorithmic logic.
