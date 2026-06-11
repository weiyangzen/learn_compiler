# Research: sources/llvm-project/clang/test/CodeGenCXX/bitfield-access-empty.cpp

Source group: `group-005781-cd8444ecdb84`
Grouped report: `Docs/researches/groups/group-005781-cd8444ecdb84_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/bitfield-access-empty.cpp`
Layout-only test for whether bitfield storage can be merged across empty members, especially `[[no_unique_address]] Empty`. The important configs are a wide target matrix split by cheap/expensive unaligned access and endianness, with `-fdump-record-layouts-simple` checked for LLVM type shape and `CGBitFieldInfo` storage offsets in `P1`–`P7`. It guards ABI-sensitive record layout decisions; study note is the contrast between `[[no_unique_address]] Empty` and ordinary `Empty e`, plus special handling of zero-width bitfields and non-trivial destructors.
