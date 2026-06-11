# Research: sources/llvm-project/clang/test/CodeGen/X86/x86_32-arguments-win32.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86_32-arguments-win32.c`
Purpose: Broad Win32 i386 ABI test covering small struct returns, vector argument passing, `fastcall`, alignment-sensitive records, and variadic behavior. Important symbols/config: early `f1_*`-`f6_*` scalar/struct cases; vector receivers `receive_vec_*`; underaligned record and aligned variadic cases; `__declspec(align)` and `__fastcall`. Dependencies/integration: checks MSVC-compatible rules such as first three vectors in registers, oversized vectors indirect, and aligned fixed variadic args passed indirectly. Risks/study notes: especially useful for understanding divergence from SysV i386 and the “bug-for-bug” commentary Clang intentionally does not follow.
