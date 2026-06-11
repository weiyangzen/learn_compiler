# Research: sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/compilation_database/build_broken.json.in

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/src/compilation_database/build_broken.json.in`
Template compilation database mixing clean files, broken files, and analyzer-triggering files. Important detail is command-string quoting/spacing variety (`"-Dvariable=value with space"`, `-I ./include`, gcc/cc/g++ alternation), which exercises shell decoding and compilation parsing. Integration role is a prepared input for `analyze-build` broken-case tests. Risk: commands are synthetic and assume the analyzer treats `main.c`/fixture paths consistently across hosts.
