# Research: sources/llvm-project/clang/test/Driver/lto-dwo.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/lto-dwo.c`
Purpose: verifies that `-gsplit-dwarf` causes a DWO output directory to be propagated to the linker/plugin, with naming influenced by default output, `-o`, and `-dumpdir`. It covers both ELF (`-plugin-opt=dwo_dir=...`) and COFF (`/dwodir:...`) spellings. Integration role: ties debug-info directory policy to LTO link actions. Study note: output naming rules are the core subject, not debug generation itself.
