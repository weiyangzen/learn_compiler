# Research: sources/llvm-project/clang/test/CodeGenCXX/convert-to-fptr.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/convert-to-fptr.cpp`
Tests conversion operators to function pointers and function references, then immediate call through the converted object. Key typedefs are `fp1/fp2/fr1/fr2`, structs `A/B`, and `main`; the risk is conflating function references with pointers or failing to call the conversion operator result.
