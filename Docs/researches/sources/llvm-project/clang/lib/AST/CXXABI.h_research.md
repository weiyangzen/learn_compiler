# Research: sources/llvm-project/clang/lib/AST/CXXABI.h

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/CXXABI.h`
Declares the abstract C++ ABI interface used by AST code. For this subset, the most relevant part is `MemberPointerInfo`, which exposes member-pointer width, alignment, and padding properties that can affect interpreter object-representation logic.

Important symbols are `getMemberPointerInfo`, `getDefaultMethodCallConv`, `isNearlyEmpty`, mangling-numbering APIs, exception copy-constructor hooks, unnamed-tag bookkeeping hooks, and the factory functions `CreateItaniumCXXABI` / `CreateMicrosoftCXXABI`. Dependencies are AST types and mangling-related forward declarations.

Integration role: this header is not bytecode runtime code itself, but it defines ABI facts the AST and member-pointer machinery may rely on. Risk/study note: member-pointer layout is ABI-specific, so any interpreter logic that assumes one representation must ultimately stay consistent with implementations of this interface.
