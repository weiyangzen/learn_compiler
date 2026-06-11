# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx0x-initializer-references.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx0x-initializer-references.cpp`
Reference-binding regression for braced-init of scalars, aggregates, arrays, temporaries, abstract-base refs, and subobjects of temporaries. Key pieces are global `extended_string_ref`, namespace `reference`, and `PR23165`; the primary risk is extra temporary materialization or incorrect lifetime extension.
