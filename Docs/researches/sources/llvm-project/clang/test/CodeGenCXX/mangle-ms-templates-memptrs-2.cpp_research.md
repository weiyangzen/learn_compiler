# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-templates-memptrs-2.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-templates-memptrs-2.cpp`
Purpose: targeted MS member-pointer NTTP file with explicit inheritance attributes and full-generality pointer-to-member mode. Templates `J` and `K` test null member-function and member-data pointers across `__single_inheritance`, `__multiple_inheritance`, `__virtual_inheritance`, and unknown inheritance; `ClassTemplate<&MostGeneral::h>` checks vbptr-offset encoding. Integration role: isolates inheritance-model-dependent member-pointer encodings from broader template noise. Risk: null values and vbptr offsets are both special cases.
