# Research: sources/llvm-project/clang/utils/check_cfc/obj_diff.py

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/check_cfc/obj_diff.py`
Utility module for object/disassembly/debug-info comparison via `objdump`. Important functions are `disassemble`, `dump_debug`, `first_diff`, and the three compare helpers; it integrates directly into `check_cfc.py` for semantic comparison of alternate outputs. Study notes: the comparison intentionally ignores `file format` lines and truncates diffs for speed, but the script is Python-version sensitive because subprocess output is handled as text-like without explicit decoding.
