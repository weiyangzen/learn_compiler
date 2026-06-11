# Research: sources/llvm-project/clang/test/Driver/pic.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/pic.c`
Large policy test for PIC/PIE/`-mdynamic-no-pic`/platform defaults. It checks cc1 relocation-model and pic-level flags, linker `-pie`/`-nopie`/crt objects, last-match-wins semantics, platform defaults on Darwin/OpenBSD/Android/Musl/Windows/Haiku, and SystemZ-only `-mpic-data-is-text-relative`; integration-wise it is the executable spec for how target triples and flags combine into relocation and link behavior. Main risk is breadth: even small target policy changes can require many updates here.
