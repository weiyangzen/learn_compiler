# Research: sources/libabigail/src/abg-diff-utils.cc

Source group: `group-004735-29d497b752a2`
Grouped report: `Docs/researches/groups/group-004735-29d497b752a2_research.md`

## `sources/libabigail/src/abg-diff-utils.cc`
Purpose: small utility implementation layer for edit-graph/LCS/SES operations used by diffing code.

- Visible helpers wrap generic diff machinery for string inputs:
  - `ends_of_furthest_d_paths_overlap`
  - `point_is_valid_in_graph`
  - `snake_end_points`
  - `compute_middle_snake`
  - `ses_len`
  - `compute_lcs`
  - `compute_ses`
- The implementation explicitly references Myers-style terminology: edit graph, furthest forward/reverse `d`-paths, snake, shortest edit script, longest common subsequence.
- Dependencies are minimal here: `abg-diff-utils.h`, internal support types like `point`, `snake`, `d_path_vec`, `edit_script`, and generic template algorithms declared elsewhere.
- Integration role: adapter layer that exposes convenient char-string versions of the generic diff algorithms used by higher-level ABI diff code.
- Risks:
  - uses `strlen`, so inputs must be NUL-terminated C strings and cannot handle embedded NUL bytes;
  - casts sizes to `int`, which is fine for ordinary strings but not ideal for very large inputs;
  - this file mostly delegates to templates elsewhere, so behavior-critical logic is not local.
- Study notes: this file is best read as API glue; the real algorithmic detail likely lives in `abg-diff-utils.h` templates and associated data structures.
