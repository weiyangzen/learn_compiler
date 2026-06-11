# Research: sources/llvm-project/clang/test/CodeGenCXX/member-alignment.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/member-alignment.cpp`
Cross-target test for function alignment and preferred alignment of member functions, comparing targets with and without “extra alignment” and MSVC mangling. `t::baz` carries explicit `[[gnu::aligned(16)]]`, while `bar`/`foo` validate target-default extra alignment for nonvirtual and virtual methods; the risk surface is backend/target hook changes altering emitted `align`/`prefalign` attributes.
