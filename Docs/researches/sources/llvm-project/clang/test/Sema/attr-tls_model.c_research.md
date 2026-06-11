# Research: sources/llvm-project/clang/test/Sema/attr-tls_model.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/attr-tls_model.c`
Purpose: validates `tls_model` attribute placement and argument parsing. Key cases distinguish illegal use on functions/non-TLS vars (`f`, `x`) from legal use on `static __thread int y`, plus bad arity, non-string literals, and invalid model names. Integration role: protects attribute application and string-enum validation for ELF TLS models; risk: repeated redeclarations of `y` intentionally stack diagnostics.
