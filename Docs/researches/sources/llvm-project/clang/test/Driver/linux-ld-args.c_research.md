# Research: sources/llvm-project/clang/test/Driver/linux-ld-args.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/linux-ld-args.c`
Purpose: isolates user linker-argument forwarding rules, including mixed `-Xlinker`/`-Wl` forms, argument ordering, `-rdynamic`, `-z` pairs, and Linux rejection of OpenBSD-only `-nopie`. Important checks are on final `ld` token ordering rather than sysroot discovery; integration role is the `gnutools::Linker::ConstructJob` pass-through layer. Risk: exact ordering is intentionally tested, so benign reordering can fail it.
