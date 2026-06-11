# Research: sources/llvm-project/clang/test/SemaCXX/cxx11-attributes-on-using-declaration.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx11-attributes-on-using-declaration.cpp`
Purpose: tests parsing and warning behavior for attributes applied to `using` declarations in C++20 mode. Important symbols are attributed `using NS::x` forms, template `S : T`, and constructor-using cases `DepBase1/2`. Dependencies are extension feature `__has_extension(cxx_attributes_on_using_declarations)`, ISO pedantic diagnostics, and attribute appertainment rules. Integration role: keeps Clang’s extension behavior stable while warning that many such attributes currently have no effect. Study note: useful for distinguishing “parses” from “semantically meaningful” in attribute support.
