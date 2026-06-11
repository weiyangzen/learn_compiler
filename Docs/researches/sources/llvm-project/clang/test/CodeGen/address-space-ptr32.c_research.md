# Research: sources/llvm-project/clang/test/CodeGen/address-space-ptr32.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/address-space-ptr32.c`
Purpose: tests MSVC `__ptr32` support on x86_64 Windows, including object size, IR type mapping to `addrspace(270)`, and implicit casts when calling normal 64-bit pointer APIs. Important symbols/config: `foo/bar/baz/fugu`, `test_calling_strlen_with_32_bit_pointer`, `addrspacecast`, and static assertion that normal pointers are still 8 bytes; integration is Microsoft ABI compatibility for 32-bit qualified pointers. Risks/study notes: mixing `__ptr32` with unqualified function signatures must insert the cast exactly once and preserve `sizeof` semantics.
