# Research: sources/llvm-project/clang/test/CodeGenCXX/bitfield-access-tail.cpp

Source group: `group-005781-cd8444ecdb84`
Grouped report: `Docs/researches/groups/group-005781-cd8444ecdb84_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/bitfield-access-tail.cpp`
Companion layout test for when Clang may reuse tail padding for bitfield storage. Structures compare POD/non-POD, packed/non-packed, and virtual-base cases (`Pod`, `PPod`, `NonPod`, `D`, `E`) under many triples, with checks focused on LLVM type packing and `CGBitFieldInfo` storage size/offset expansion from 24 to 32 bits. Integration role is record-layout/codegen policy around tail padding legality; risks are ABI drift across targets and the non-POD/virtual inheritance cases where reuse must be conservative.
