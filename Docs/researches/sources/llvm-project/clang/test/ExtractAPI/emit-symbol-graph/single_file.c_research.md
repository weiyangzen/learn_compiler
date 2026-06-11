# Research: sources/llvm-project/clang/test/ExtractAPI/emit-symbol-graph/single_file.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/emit-symbol-graph/single_file.c`
Minimal `-emit-symbol-graph` smoke test for a single C source file. It verifies module metadata from `--product-name=basicfile`, one `main` function symbol, normalized generator text, and absence of warnings/errors. Study note: useful baseline for distinguishing per-file emission behavior from the more complex multifile case.
