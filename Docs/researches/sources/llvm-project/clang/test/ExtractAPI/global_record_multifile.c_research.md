# Research: sources/llvm-project/clang/test/ExtractAPI/global_record_multifile.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/global_record_multifile.c`
Same semantic coverage as `global_record.c`, but sourced from three headers passed together to `%clang -extract-api`. It ensures symbols from known inputs are merged into one graph, with `num` from `input1.h`, `add` and its docs from `input2.h`, and the unavailable declaration in `input3.h` still suppressed. Risk: file ordering and source-location expectations are part of the contract here.
