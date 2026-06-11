# Research: sources/llvm-project/clang/tools/scan-build-py/tests/unit/test_clang.py

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/tests/unit/test_clang.py`
Covers `clang.py`: version lookup, `-###` expansion parsing, checker discovery, active-checker predicates, CTU capability failure, and triple extraction. Dependencies include a working `clang` and the test tempdir helper. Integration role is protecting the subprocess/parsing boundary with clang. Risk: output-format changes in clang can break tests without any Python code change.
