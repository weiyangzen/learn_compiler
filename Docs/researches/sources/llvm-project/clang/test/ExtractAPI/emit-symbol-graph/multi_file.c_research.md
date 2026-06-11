# Research: sources/llvm-project/clang/test/ExtractAPI/emit-symbol-graph/multi_file.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/emit-symbol-graph/multi_file.c`
Tests `-emit-symbol-graph` across two translation units and a shared header, producing one `.symbols.json` per source file under `--symbol-graph-dir`. `main.c.symbols.json` must include header-declared `testfunc`/`testfunc2` plus local `main`, while `test.c.symbols.json` includes only the header declarations; the module name comes from `--product-name=multifile_test`. Risk/study note: this is about file-partitioning behavior, not AST ownership of definitions, so line locations intentionally point back to `test.h`.
