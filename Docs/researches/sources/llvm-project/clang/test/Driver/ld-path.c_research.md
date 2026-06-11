# Research: sources/llvm-project/clang/test/Driver/ld-path.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/ld-path.c`
Purpose: verifies `--ld-path=` resolution order across `-B`, `COMPILER_PATH`, `PATH`, relative/absolute names, and interaction with `-fuse-ld=` and `-working-directory`. Important dependencies are environment mutation and sysrooted fake linker trees; integration role is driver linker executable discovery. Study note: this test documents the distinction between bare names and slash-containing paths.
