# Research: sources/llvm-project/clang/test/CodeGen/X86/x86-vec-struct-packing.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86-vec-struct-packing.c`
Purpose: Compare packed struct layout containing intrinsic vector types on Windows vs non-Windows ABIs. Important symbols/config: `#pragma pack(1)`, structs around `__m64/__m128/__m256/__m512` variants, compile-time size checks via negative arrays, record-layout dumps. Dependencies/integration: `<x86intrin.h>`; Windows keeps natural vector alignment and pads heavily, Darwin packed layout collapses alignment to 1. Risks/study notes: direct evidence that MS layout rules trump pack(1) for these vector members.
