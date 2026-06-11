# Research: sources/llvm-project/clang/lib/Headers/vadefs.h

Source group: `group-004941-b544f7ca3391`
Grouped report: `Docs/researches/groups/group-004941-b544f7ca3391_research.md`

## `sources/llvm-project/clang/lib/Headers/vadefs.h`
MSVC-compatibility shim that only activates under `_MSC_VER`; otherwise it defers to the next system `vadefs.h`. It includes the system header first, then overrides `_crt_va_*` and `__crt_va_*` macros to Clang builtins for `va_start`, `va_end`, and `va_arg`; integration role is making MSVC CRT varargs headers work correctly under Clang. Risk/study note: macro interception is version-sensitive and intentionally piggybacks on system-header naming conventions.
