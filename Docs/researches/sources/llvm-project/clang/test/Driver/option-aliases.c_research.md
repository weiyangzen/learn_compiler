# Research: sources/llvm-project/clang/test/Driver/option-aliases.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/option-aliases.c`
Confirms long-form option aliases map to canonical cc1 arguments. The visible checks show `--undefine-macro` becoming `-U`, `--save-temps` injecting a preprocessing step, and `--output` mapping to `-o`; integration-wise this is a small regression net for alias-table parsing in the driver. Risk is low but the file is useful when tracing how GNU-style aliases normalize before cc1.
