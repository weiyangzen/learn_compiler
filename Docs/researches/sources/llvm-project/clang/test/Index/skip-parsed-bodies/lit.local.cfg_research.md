# Research: sources/llvm-project/clang/test/Index/skip-parsed-bodies/lit.local.cfg

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/skip-parsed-bodies/lit.local.cfg`
Purpose: local lit configuration restricting test discovery to `.json` files in this directory. The only configuration knob is `config.suffixes = [".json"]`, meaning the compile database drives execution rather than the adjacent headers/sources directly. Study note: this is harness plumbing, not compiler logic.
