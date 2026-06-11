# Research: sources/llvm-project/clang/test/CodeGen/attr-target-clones.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-target-clones.c`
Purpose: general x86/x86_64 `target_clones` coverage across Linux, Darwin, and Windows, showing ifunc-based dispatch on Itanium-like targets versus callable resolver bodies on Windows. Important symbols are `internal`, `foo`, `foo_dupes`, `unused`, `inherited`, `foo_inline*`, `foo_used_no_defn`, and `isa_level`, plus external CPU feature globals. Integration role is core multiversioning infrastructure across linkage kinds and platform ABIs; study note is to compare how the same source becomes an ifunc on ELF/Mach-O but a dispatcher function on COFF.
