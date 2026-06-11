# Research: sources/llvm-project/clang/test/CodeGen/X86/usermsr-builtins-error-32.c

Source group: `group-005735-6c98b9652032`
Grouped report: `Docs/researches/groups/group-005735-6c98b9652032_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/usermsr-builtins-error-32.c`
- Purpose: negative test showing User MSR builtins are unavailable on 32-bit targets even with `+usermsr`.
- Key symbols/config: `_urdmsr`, `_uwrmsr`, `expected-error {{call to undeclared function ...}}`; run line uses `-verify`.
- Dependencies/integration: includes `<x86gprintrin.h>`; validates header gating by target width.
- Risks/study notes: confirms API surface restrictions happen at declaration time, not later in codegen.
