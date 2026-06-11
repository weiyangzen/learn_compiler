# Research: sources/llvm-project/clang/test/Frontend/optimization-remark-extra-analysis.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/optimization-remark-extra-analysis.c`
Purpose: regression for “extra analysis” remarks under `-Rpass-missed=gvn`. It uses a simple redundant-load pattern and `-verify` to confirm the missed-optimization remark text appears.
