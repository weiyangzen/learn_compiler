# Research: sources/llvm-project/clang/test/Driver/lld-repro.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/lld-repro.c`
Purpose: checks that linker crash diagnostics/reproducer tarballs are emitted for `lld` link failures when configured, including stdin source input that cannot be re-preprocessed. Important symbols are response-file setup, `-gen-reproducer=error`, `-fcrash-diagnostics=*`, and checks for both the undefined-symbol error and reproducer notes; integration role is crash-diagnostics plumbing between Clang and the linker. Study note: it also verifies negative cases where linker reproducers should not be produced.
