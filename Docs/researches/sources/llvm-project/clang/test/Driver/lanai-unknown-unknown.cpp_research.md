# Research: sources/llvm-project/clang/test/Driver/lanai-unknown-unknown.cpp

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/lanai-unknown-unknown.cpp`
Purpose: ABI/data-layout test for Lanai using emitted LLVM IR. Important symbols are global `align_*` initializers, return-type calling-convention checks (`signext`/`zeroext`), builtin typedefs, and `sizeof`-driven template instantiations; integration role is locking down Lanai frontend ABI assumptions visible in IR. Study note: this is one of the few files here that tests actual target layout semantics rather than just driver arguments.
