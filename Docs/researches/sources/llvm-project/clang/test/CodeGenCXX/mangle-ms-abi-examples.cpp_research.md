# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-abi-examples.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-abi-examples.cpp`
Purpose: Microsoft ABI local-class example suite using nested local classes with virtual destructors. `A::foo`, inline `foo`, `C::D`, and `E::baz` check local vftable/typeinfo names and a version split between MSVC 2013 and 2015. Integration role: documents and locks Clang compatibility with real MSVC local-scope numbering. Risk/study: numbering around nested functions and local classes differs by compatibility version.
