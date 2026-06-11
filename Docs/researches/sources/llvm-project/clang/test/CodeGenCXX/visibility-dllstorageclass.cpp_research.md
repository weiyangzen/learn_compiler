# Research: sources/llvm-project/clang/test/CodeGenCXX/visibility-dllstorageclass.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/visibility-dllstorageclass.cpp`
Purpose: map Windows DLL storage class semantics to ELF-style visibility under `-fvisibility-from-dllstorageclass`, including explicit override flags. It tests locals, functions, variables, aliases, declarations, weak declarations, type visibility, `#pragma GCC visibility`, and how `dllexport`/`dllimport` override attributes. Risk is precedence bugs between command-line defaults, DLL storage, and source annotations.
