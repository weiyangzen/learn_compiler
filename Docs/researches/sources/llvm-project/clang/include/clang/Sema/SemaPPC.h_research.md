# Research: sources/llvm-project/clang/include/clang/Sema/SemaPPC.h

Source group: `group-004812-6b312b24d08c`
Grouped report: `Docs/researches/groups/group-004812-6b312b24d08c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaPPC.h`
Small PowerPC-specific semantic hook set focused on builtin validation and ABI-sensitive warnings. Important entry points are `CheckPPCBuiltinFunctionCall`, `BuiltinPPCMMACall`, `BuiltinVSX`, `CheckPPCMMAType`, `checkAIXMemberAlignment`, and `checkTargetClonesAttr`; together they cover PPC MMA/VSX intrinsics, AIX byval alignment compatibility, and target-clones attribute normalization. Dependencies are minimal (`TargetInfo`, `CallExpr`, `QualType`, `SourceLocation`), so this header is a target plug-in for generic Sema builtin/attribute dispatch. Risk is target ABI drift: the AIX alignment warning exists specifically to flag binary incompatibility, and builtin checkers must stay synchronized with target intrinsic signatures.
