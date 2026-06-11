# Research: sources/libabigail/tests/test-diff-suppr.cc

Source group: `group-004748-cd8f370e961b`
Grouped report: `Docs/researches/groups/group-004748-cd8f370e961b_research.md`

## `sources/libabigail/tests/test-diff-suppr.cc`
- Purpose: black-box regression harness for `abidiff` suppression behavior. `InOutSpec in_out_specs[]` is a large fixture matrix covering type, typedef, struct, function, variable, SONAME, alias, leaf-change, non-reachable-type, ABI XML, and bug-regression scenarios.
- Important symbols/config: `test_task::perform()` builds an `abidiff` command from `get_build_dir()/tools/abidiff`, appends `spec.abidiff_options`, optional `--suppressions`, optional `--hd1/--hd2`, redirects output to `out_report_path`, checks exit bits via `abidiff_status_has_error`, then `diff -u`s against the reference report. `main()` supports `--no-parallel`, sizes the worker queue from `abigail::workers::get_number_of_threads()`, and rejects duplicate output paths before scheduling.
- Dependencies/integration/risks/study notes: depends on `abg-workers`, `abg-tools-utils`, and `test-utils`; it validates the CLI surface rather than internal APIs. Visible risks are shell command construction without quoting, high brittleness from the giant inline fixture table, and suspicious fixture data that is worth double-checking during study (`libtest23...v1.so ` has a trailing space; several `test20` “suppression” entries point at `...report-*.txt` paths, not obviously suppression specs).
