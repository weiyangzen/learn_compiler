# Research: sources/llvm-project/clang/lib/Basic/Targets/Xtensa.h

Source group: `group-004855-ade32cdd4105`
Grouped report: `Docs/researches/groups/group-004855-ade32cdd4105_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/Xtensa.h`
- Purpose: Declares Xtensa target layout, register names, builtin va_list model, CPU validation, and limited asm constraint support.
- Important symbols/configuration: Constructor forces little-endian for now, uses 64-bit alignment for `long long`/`double`, sets 32-bit atomic width limits, and chooses `XtensaABIBuiltinVaList`; only asm constraint `'a'` is accepted; CPU validation only recognizes `"generic"`.
- Dependencies/integration: Feeds semantic/codegen decisions through `TargetInfo`; includes builtin/target-builtins headers even though `getTargetBuiltins()` returns empty.
- Risks/study notes: CPU handling is intentionally skeletal; comment/code mismatch potential exists because `CPU` is stored but not otherwise used in visible code; target capability macros in `.cpp` are not data-driven from feature state.
