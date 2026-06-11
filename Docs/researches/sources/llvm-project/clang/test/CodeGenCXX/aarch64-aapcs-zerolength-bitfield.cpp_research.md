# Research: sources/llvm-project/clang/test/CodeGenCXX/aarch64-aapcs-zerolength-bitfield.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-aapcs-zerolength-bitfield.cpp`
Purpose: validates AArch64 AAPCS struct layout rules around zero-length and anonymous bit-fields. The many `static_assert`s encode expected `offsetof`, `sizeof`, and `alignof` outcomes across `char`/`short`/`int`/`long` separators and mixed bit-field sequences. This is ABI-layout coverage, not runtime behavior; the risk is target layout drift that silently breaks C++ interop and binary compatibility.
