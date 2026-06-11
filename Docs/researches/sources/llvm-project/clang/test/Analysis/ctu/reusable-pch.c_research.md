# Research: sources/llvm-project/clang/test/Analysis/ctu/reusable-pch.c

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/reusable-pch.c`
Self-contained CTU/PCH reuse test built with `split-file`. Key config is `%{ctu_analysis}` plus optional `-fvalidate-ast-input-files-content`; the file proves content validation allows reuse of a PCH after source `mtime` drift, while disabling validation must fail import with the expected stale-PCH diagnostics.
