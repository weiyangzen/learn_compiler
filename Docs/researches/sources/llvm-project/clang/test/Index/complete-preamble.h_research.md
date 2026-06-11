# Research: sources/llvm-project/clang/test/Index/complete-preamble.h

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-preamble.h`
Purpose: header fixture defining `std::wibble` while wrapped in diagnostic push/pop pragmas and an empty reopened `std` namespace. It feeds preamble-related tests and also ensures pragmas do not interfere with preamble symbol availability.
