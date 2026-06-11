# Research: sources/llvm-project/clang/test/Driver/extract-api-multiheader.h

Source group: `group-005808-5c9bf688d676`
Grouped report: `Docs/researches/groups/group-005808-5c9bf688d676_research.md`

## `sources/llvm-project/clang/test/Driver/extract-api-multiheader.h`
Purpose: checks multi-header `-extract-api` phase graph: separate preprocessors feeding one `api-extractor` action. Role: driver phase construction contract for API extraction. Risk: action graph could accidentally serialize into multiple extractors.
