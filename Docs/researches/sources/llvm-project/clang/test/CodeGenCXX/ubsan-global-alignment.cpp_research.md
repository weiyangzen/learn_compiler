# Research: sources/llvm-project/clang/test/CodeGenCXX/ubsan-global-alignment.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-global-alignment.cpp`
This test checks alignment sanitizer behavior on external globals. `load_extern_global()` documents a known constant-folding gap where no diagnostic is emitted for `g_S.I`, while `load_from_extern_array()` must emit a real runtime alignment check for `array_S[I].I`. Study note: the file is partly a regression harness for PR32630.
