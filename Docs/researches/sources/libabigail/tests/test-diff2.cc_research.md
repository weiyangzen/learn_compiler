# Research: sources/libabigail/tests/test-diff2.cc

Source group: `group-004748-cd8f370e961b`
Grouped report: `Docs/researches/groups/group-004748-cd8f370e961b_research.md`

## `sources/libabigail/tests/test-diff2.cc`
- Purpose: interactive driver for algorithms in `abg-diff-utils.{h,cc}`; it is closer to a developer sandbox than an automated assertion-heavy test.
- Important symbols/config: `options` captures simple flags (`--seslen`, `--reverse`, `--middle-snake`, `--lcs`, `--ses`) and two positional strings. `main()` dispatches to `ses_len`, `compute_middle_snake`, `compute_lcs`, or `compute_ses`/`display_edit_script`.
- Dependencies/integration/risks/study notes: depends only on `abg-diff-utils.h`. Parsing is intentionally minimal: unknown options just force help, and multiple action flags are not rejected, so behavior is precedence-based (`ses_len` wins over the rest).
