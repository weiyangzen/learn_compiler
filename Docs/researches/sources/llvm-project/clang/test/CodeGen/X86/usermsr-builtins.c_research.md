# Research: sources/llvm-project/clang/test/CodeGen/X86/usermsr-builtins.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/usermsr-builtins.c`
- Purpose: positive x86_64 codegen coverage for User MSR builtins.
- Key symbols/config: `_urdmsr`, `_uwrmsr`, and constant-argument variants; run line requires `+usermsr`, `-Wall -Werror -pedantic`.
- Dependencies/integration: uses `<x86gprintrin.h>`; checks lowering to `llvm.x86.urdmsr` and `llvm.x86.uwrmsr`.
- Risks/study notes: complements the 32-bit error test; useful for studying feature-gated header exposure and builtin overloading with immediate-like constant arguments.
