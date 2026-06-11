# Research: sources/llvm-project/clang/lib/Headers/zos_wrappers/builtins.h

Source group: `group-004943-7bb71ce40fe0`
Grouped report: `Docs/researches/groups/group-004943-7bb71ce40fe0_research.md`

## `sources/llvm-project/clang/lib/Headers/zos_wrappers/builtins.h`
- Purpose: z/OS wrapper that augments the platform’s `builtins.h` with vector intrinsics when appropriate.
- Important symbols/configuration: active only under `__MVS__`; includes the platform’s next `builtins.h`; if `__VEC__` is set, also includes `vecintrin.h`.
- Dependencies: z/OS system headers via `#include_next`, optional vector intrinsic header.
- Integration role: platform-specific compatibility layer to make Clang’s z/OS environment expose expected builtin/vector facilities.
- Risks: inert on non-`__MVS__` builds; behavior depends on system header layout and vector mode macros.
- Study notes: another thin environment shim, similar in spirit to `yvals_core.h` but for z/OS.
