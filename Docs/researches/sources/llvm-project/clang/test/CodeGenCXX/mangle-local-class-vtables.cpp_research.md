# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-local-class-vtables.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-local-class-vtables.cpp`
Purpose: exercises vtable/typeinfo mangling for local classes with virtual functions defined inside functions and member functions. `G()` and `J::K()` each declare local `struct C : I` variants, forcing distinct vtables, typeinfos, ctors, and virtual method symbols. Integration role: checks that repeated local class names in different blocks still get distinct RTTI/vtable names and method numbering. Risk/study: local virtual classes combine two fragile areas, local naming and RTTI emission.
