# Research: sources/llvm-project/clang/tools/scan-build-py/tests/functional/cases/test_from_cmd.py

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/cases/test_from_cmd.py`
Exercises `scan-build-py` against live build commands in both direct-wrapper and intercept-first modes. It verifies report-directory cleanup rules and that both C and C++ compiler interposition paths produce plist reports. Integration role is end-to-end coverage of the top-level command UX, not just library calls. Risk: tests assume command names like `scan-build-py` and `make` are available in PATH and that a single empty translation unit still yields a report.
