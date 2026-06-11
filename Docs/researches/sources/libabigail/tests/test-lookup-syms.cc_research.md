# Research: sources/libabigail/tests/test-lookup-syms.cc

Source group: `group-004748-cd8f370e961b`
Grouped report: `Docs/researches/groups/group-004748-cd8f370e961b_research.md`

## `sources/libabigail/tests/test-lookup-syms.cc`
- Purpose: CLI regression harness for the `abisym` symbol lookup tool.
- Important symbols/config: `InOutSpec` captures ELF input, symbol query, options (e.g. `--demangle`, `--no-absolute-path`), reference report, and output report. `main()` builds `tools/abisym` commands, redirects stdout to build outputs, and diffs against reference files while updating test counters.
- Dependencies/integration/risks/study notes: integration is black-box tool testing. Unlike `test-diff-suppr.cc`, this harness does not guard output-path uniqueness; two specs intentionally reuse some output/reference names, so safe execution depends on the loop staying sequential.
