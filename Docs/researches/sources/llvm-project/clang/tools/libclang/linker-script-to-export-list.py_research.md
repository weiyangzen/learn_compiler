# Research: sources/llvm-project/clang/tools/libclang/linker-script-to-export-list.py

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/libclang/linker-script-to-export-list.py`
- Purpose: converts the linker version script into a plain export list for platforms that do not use linker version scripts.
- Important symbols/config: regex extracts indented `clang_*` identifiers up to `;` and writes one symbol per line.
- Dependencies/integration/risk: build-tooling helper tied to `libclang.map` formatting conventions. Risk is brittleness: it ignores non-`clang_` exports and assumes current indentation/syntax shape.
