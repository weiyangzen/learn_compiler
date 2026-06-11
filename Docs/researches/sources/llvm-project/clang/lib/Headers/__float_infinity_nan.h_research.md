# Research: sources/llvm-project/clang/lib/Headers/__float_infinity_nan.h

Source group: `group-004922-04012e84cbe1`
Grouped report: `Docs/researches/groups/group-004922-04012e84cbe1_research.md`

## `sources/llvm-project/clang/lib/Headers/__float_infinity_nan.h`
- Purpose: defines standard `INFINITY` and `NAN` macros using Clang builtins.
- Important symbols: `INFINITY` as `__builtin_inff()` and `NAN` as `__builtin_nanf("")`.
- Dependencies/integration: meant to slot into `<float.h>`/`<math.h>` style assembly after first undefining any prior definitions.
- Risks/study notes: intentionally targets C23 wording noted in comments; behavior is entirely builtin-driven, so portability is tied to Clang support.
