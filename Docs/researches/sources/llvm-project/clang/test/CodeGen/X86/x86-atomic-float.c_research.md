# Research: sources/llvm-project/clang/test/CodeGen/X86/x86-atomic-float.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86-atomic-float.c`
Purpose: Same pattern as the double test, but for `_Atomic float` and one integer control case. Important symbols/config: `test_int_inc`, `test_float_post_inc/post_dc/pre_dc/pre_inc`; checks `atomicrmw add/fadd/fsub` and follow-up scalar ops for pre forms. Dependencies/integration: generated checks from `update_cc_test_checks.py`; same IR expected on i686 and x86_64. Risks/study notes: minimal surface area; useful as baseline that float atomics use direct LLVM floating atomicrmw, not CAS expansion.
