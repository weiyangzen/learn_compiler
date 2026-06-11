# Research: sources/llvm-project/clang/test/Sema/bpf-attr-preserve-static-offset-warns.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/bpf-attr-preserve-static-offset-warns.c`
Purpose: BPF-side applicability test for `preserve_static_offset`. Valid cases are record declarations (`foo`, `quux`, `doug`); invalid cases include typedefs, fields, vars, functions, params, locals, and attribute arguments (`buz`). Integration role: defines exact legal attachment points for static-offset preservation metadata.
