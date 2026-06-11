# Research: sources/llvm-project/clang/lib/Headers/xsavesintrin.h

Source group: `group-004943-7bb71ce40fe0`
Grouped report: `Docs/researches/groups/group-004943-7bb71ce40fe0_research.md`

## `sources/llvm-project/clang/lib/Headers/xsavesintrin.h`
- Purpose: exposes XSAVES/XRSTORS intrinsics for supervisor-aware compacted state save/restore.
- Important symbols/configuration: `__DEFAULT_FN_ATTRS` targets `"xsaves"`; wrappers `_xsaves`, `_xrstors`, and x86_64-only `_xrstors64`, `_xsaves64`.
- Dependencies: direct builtins `__builtin_ia32_xsaves*` / `xrstors*`.
- Integration role: completes the xsave-family header set with the “S” variants while keeping the same wrapper pattern.
- Risks: same architectural sensitivity as the other xsave headers, plus supervisor-state implications that are only documented, not guarded, here.
- Study notes: very small header; useful mainly to trace feature-to-builtin naming conventions across the intrinsic library.
