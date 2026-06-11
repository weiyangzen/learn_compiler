# Research: sources/llvm-project/clang/test/CodeGenCXX/tail-padding.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/tail-padding.cpp`
ABI regression for copy/move constructor emission in the presence of virtual bases and `[[no_unique_address]]`, specifically how many bytes may be memcpy’d without trampling base subobjects. The three namespaces isolate cases where only 7 bytes are safe, where full 8-byte copies are valid, and where `[[no_unique_address]]` changes whether the virtual base overlaps. This is binary-layout-critical and should be studied before changing nvsize/data-size calculations.
