# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-no-rtti-data.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-no-rtti-data.cpp`
Purpose: verifies `-fno-rtti-data` suppresses RTTI pointers in vftables while leaving runtime RTTI uses working. Key symbols are `S/U`, `typeid(*getS())`, and `dynamic_cast<U&>(*getS())`, with checks for vftable shape and `__RTDynamicCast` arguments. Dependencies/integration: MS RTTI runtime calls remain referenced even when vtable RTTI slots are removed. Risks/study notes: distinguishes “no RTTI data in objects” from “no RTTI operations at all”.
