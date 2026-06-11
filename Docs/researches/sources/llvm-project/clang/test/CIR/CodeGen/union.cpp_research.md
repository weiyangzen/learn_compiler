# Research: sources/llvm-project/clang/test/CIR/CodeGen/union.cpp

Source group: `group-005063-61bc7b1df8ea`
Grouped report: `Docs/researches/groups/group-005063-61bc7b1df8ea_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/union.cpp`
Purpose: C++ union analogue of the C union access test, checking that all union members are preserved in CIR metadata and that accesses lower correctly.

Important symbols/configuration: union `U` with `bool`, `short`, `int`, `float`, `double`, and `shouldGenerateUnionAccess`. CIR checks multiple `cir.get_member` calls against the same union base; LLVM/OGCG flatten physical storage to `%union.U = type { double }`.

Dependencies/integration: mostly a type/access regression pin. Unlike the C file, it does not focus on packed/padded forms or incomplete types.

Risks/study notes: good minimal example of the distinction between logical member set in CIR and physical storage choice in LLVM. OGCG’s argument coercion/store path differs from CIR->LLVM, which is worth remembering when comparing frontend-generated IR.
