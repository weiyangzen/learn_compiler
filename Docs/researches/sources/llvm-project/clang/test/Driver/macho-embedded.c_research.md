# Research: sources/llvm-project/clang/test/Driver/macho-embedded.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/macho-embedded.c`
Purpose: tests embedded Mach-O target normalization for ARM Thumb variants, ABI selection (`aapcs` vs `apcs-gnu`), relocation model, and version-min warning/error handling for embedded Apple targets. Integration role: guards a niche but tricky Darwin-target normalization path. Study note: embedded triples are rewritten to `*-apple-unknown-macho` here.
