# Research: sources/llvm-project/clang/test/CodeGenCXX/virtual-base-destructor-call.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-base-destructor-call.cpp`
Purpose: check complete/base/deleting destructor sequencing for templates with virtual bases (`basic_ios`, `basic_istream`, `basic_iostream`). The FileCheck patterns distinguish `D1`, `D2`, and `D0`, ensuring complete dtors call virtual-base dtors and deleting dtors call `operator delete`. Integration role is Itanium destructor ABI correctness with virtual inheritance.
