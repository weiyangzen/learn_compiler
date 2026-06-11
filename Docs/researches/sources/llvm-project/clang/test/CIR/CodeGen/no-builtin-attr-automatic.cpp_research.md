# Research: sources/llvm-project/clang/test/CIR/CodeGen/no-builtin-attr-automatic.cpp

Source group: `group-005060-81757c8df134`
Grouped report: `Docs/researches/groups/group-005060-81757c8df134_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/no-builtin-attr-automatic.cpp`
Purpose: checks automatic propagation of `no_builtin` restrictions from command-line flags and declarations onto CIR function attributes and call-site attributes.  
Important symbols/configuration: runs with `-fno-builtin-memset` and also with global `-fno-builtin`; tests `__attribute__((no_builtin))`, `no_builtin("memcpy")`, and a user-defined `memset`; key expected attribute is CIR `nobuiltins = [...]` and LLVM `no-builtins` / `no-builtin-*`.  
Dependencies/integration role: ties frontend flags, declaration attributes, and call lowering together so CIR and LLVM preserve builtin-disabling semantics uniformly.  
Risks/study notes: merge behavior matters: file-specific builtin suppression and global `-fno-builtin` interact differently, and call-site `nobuiltin` on the LLVM side must stay aligned with CIR’s explicit list encoding.
