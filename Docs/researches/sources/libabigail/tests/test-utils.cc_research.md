# Research: sources/libabigail/tests/test-utils.cc

Source group: `group-004748-cd8f370e961b`
Grouped report: `Docs/researches/groups/group-004748-cd8f370e961b_research.md`

## `sources/libabigail/tests/test-utils.cc`
- Purpose: shared runtime helpers for tests.
- Important symbols/config: `get_src_dir()` and `get_build_dir()` expose compile-time macros `ABIGAIL_SRC_DIR` / `ABIGAIL_BUILD_DIR` through thread-local static pointers. `emit_test_status_and_update_counters()` prints failures plus the exact command, and `emit_test_summary()` prints colored SUCCESS/FAILURE totals.
- Dependencies/integration/risks/study notes: almost every shell-based test harness depends on this file for path roots and result formatting. The use of `__thread` is a small portability detail worth noting when studying cross-platform behavior.
