# Research: sources/llvm-project/clang/test/Driver/immediate-options.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/immediate-options.c`
Purpose: tests immediate driver actions like `--help`, `--help-hidden`, and `-dumpversion`. Important checks ensure Clang-only visible options appear, hidden-only options stay hidden, and Flang-only options are absent; integration role is CLI surface curation. Risk: help text churn can break the test without behavior changes.
