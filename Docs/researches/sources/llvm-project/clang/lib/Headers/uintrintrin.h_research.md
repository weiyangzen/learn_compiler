# Research: sources/llvm-project/clang/lib/Headers/uintrintrin.h

Source group: `group-004941-b544f7ca3391`
Grouped report: `Docs/researches/groups/group-004941-b544f7ca3391_research.md`

## `sources/llvm-project/clang/lib/Headers/uintrintrin.h`
Exposes x86-64 user-interrupt intrinsics behind `<x86gprintrin.h>` and `__target__("uintr")`. Important symbols are the `__uintr_frame` layout plus `_clui`, `_stui`, `_testui`, and `_senduipi`, all mapped to dedicated builtins and documented with architectural pseudocode; integration role is a compiler-side ABI surface for user interrupt control and sending. Risks/study notes: everything is `__x86_64__`-only, heavily privilege/mode dependent according to comments, and `_senduipi` has complex architectural validity conditions that are not enforced by the C type system.
