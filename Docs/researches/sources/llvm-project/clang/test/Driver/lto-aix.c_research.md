# Research: sources/llvm-project/clang/test/Driver/lto-aix.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/lto-aix.c`
Purpose: AIX-specific LTO driver test covering plugin library discovery, `-mcpu`/optimization forwarding, `vec-extabi`, debugger tuning, strict dwarf, CSPGO, and integrated-assembler flags. Important symbols are `-bplugin:` and `-bplugin_opt:` options passed to the AIX linker plugin. Integration role: captures the non-ELF LTO contract for AIX/XCOFF. Risk: lots of policy is encoded in exact linker plugin arguments.
