# Research: sources/libabigail/tests/test-utils.h

Source group: `group-004748-cd8f370e961b`
Grouped report: `Docs/researches/groups/group-004748-cd8f370e961b_research.md`

## `sources/libabigail/tests/test-utils.h`
- Purpose: declarations and terminal-color constants shared across tests.
- Important symbols/config: pulls in `config.h`, declares `get_src_dir()`, `get_build_dir()`, `emit_test_status_and_update_counters()`, and `emit_test_summary()`, and defines ANSI color macros used in summaries.
- Dependencies/integration/risks/study notes: this header is the lightweight glue between generated build configuration and the test harness layer.
