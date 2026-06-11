# Research: sources/llvm-project/clang/lib/Headers/varargs.h

Source group: `group-004941-b544f7ca3391`
Grouped report: `Docs/researches/groups/group-004941-b544f7ca3391_research.md`

## `sources/llvm-project/clang/lib/Headers/varargs.h`
Legacy compatibility header that intentionally errors out in normal use. Outside an MVS `include_next` escape hatch, it emits `#error "Please use <stdarg.h> instead of <varargs.h>"`; integration role is effectively deprecation enforcement. Study note: this file is meant to stop non-MVS codepaths, not provide functionality.
