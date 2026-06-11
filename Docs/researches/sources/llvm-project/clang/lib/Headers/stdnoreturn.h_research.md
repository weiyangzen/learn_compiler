# Research: sources/llvm-project/clang/lib/Headers/stdnoreturn.h

Source group: `group-004941-b544f7ca3391`
Grouped report: `Docs/researches/groups/group-004941-b544f7ca3391_research.md`

## `sources/llvm-project/clang/lib/Headers/stdnoreturn.h`
Compatibility header for the legacy `noreturn` macro. It defers to MVS when needed, otherwise defines `noreturn` as `_Noreturn` plus `__noreturn_is_defined`, and carries comments about C23 deprecation without emitting diagnostics. Integration role is source-compatibility only; study note is that inclusion itself is deprecated in modern C even though the macro remains available here.
