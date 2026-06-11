# Research: sources/llvm-project/clang/test/CodeGenCXX/apple-kext-no-staticinit-section.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/apple-kext-no-staticinit-section.cpp`
- Purpose: Ensures global object initialization code in kext mode is not placed into the usual Mach-O `__TEXT,__StaticInit` section.
- Key points: global `foo a, b, c;` plus out-of-line destructor are enough to trigger init emission, and the test simply checks the forbidden section name is absent. Study note: this is a section-placement policy check.
