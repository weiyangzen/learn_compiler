# Research: sources/llvm-project/clang/test/CIR/CodeGen/mms-bitfields.c

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/mms-bitfields.c`
- Purpose: validates Microsoft-compatible record layout for bitfields under `-fms-layout-compatibility=microsoft`.
- Important symbols/configuration: records `s1`, `s2`, `s3`, packed `Inner`, and packed union `HEADER` with nested `struct A`; checks only resulting CIR/LLVM record shapes, not accesses.
- Dependencies/integration: driven by target layout and `#pragma pack`; relevant to ABI/binary layout since field storage units and zero-width bitfield splitting determine emitted record members.
- Risks/study notes: these tests are layout-only but critical; wrong record decomposition here would corrupt all later field access and interop behavior.
