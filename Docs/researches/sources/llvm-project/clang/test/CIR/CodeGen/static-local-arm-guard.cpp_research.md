# Research: sources/llvm-project/clang/test/CIR/CodeGen/static-local-arm-guard.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/static-local-arm-guard.cpp`
Purpose: tests AArch64 static-local guard behavior under `-fno-threadsafe-statics`, covering both byte-sized and word-sized guards. Important symbols/config are target `aarch64-unknown-linux-gnu`, guard globals `_ZGV...`, the ARM rule “check only bit 0”, and the split between `byte_guard` and inline `word_guard`. Integration role: this is a target-specific ABI test for static-local initialization, comparing CIR to OGCG/LLVM. Risks/study notes: comments explicitly mark current CIR LoweringPrepare support gaps; guard size and bit interpretation are the critical ABI details.
