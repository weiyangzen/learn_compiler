# Research: sources/llvm-project/clang/test/Driver/ps4-ps5-linker-non-win.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/ps4-ps5-linker-non-win.c`
Purpose: verifies non-Windows linker executable selection for PS4/PS5. Important mechanics are synthetic `orbis-ld` and `prospero-lld` on `PATH`, shared-linking passthrough, and rejection of `-fuse-ld=gold` with a target-specific error. Integration role: locks console toolchain linker naming and disallows user linker substitution. Risk/study note: useful for studying hardwired toolchain behavior separate from generic ELF flows.
