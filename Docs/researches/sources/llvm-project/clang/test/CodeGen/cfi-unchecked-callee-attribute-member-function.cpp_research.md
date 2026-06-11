# Research: sources/llvm-project/clang/test/CodeGen/cfi-unchecked-callee-attribute-member-function.cpp

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfi-unchecked-callee-attribute-member-function.cpp`
- Purpose: verifies that `cfi_unchecked_callee` suppresses member-function CFI checks for both virtual and nonvirtual member pointers.
- Important symbols/configuration: `MemberFuncCall` uses normal member pointer type; `MemberFuncCallNoCFI` uses `void (CFI_UNCHECKED_CALLEE A::*p)()`.
- Dependencies/integration: checked version emits `llvm.type.test` on vtable slot or nonvirtual function pointer and branches to CFI failure; unchecked version omits those tests but preserves normal member-pointer ABI lowering.
- Risks/study notes: this is specifically about stripping CFI validation while leaving Itanium member-pointer mechanics intact.
