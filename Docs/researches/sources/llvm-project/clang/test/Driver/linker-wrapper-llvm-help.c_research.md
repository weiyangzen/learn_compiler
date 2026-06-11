# Research: sources/llvm-project/clang/test/Driver/linker-wrapper-llvm-help.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/linker-wrapper-llvm-help.c`
Purpose: confirms `clang-linker-wrapper` accepts LLVM-option listing forms via `-mllvm --help` and `--offload-opt=--help`. Important checks look for pass-manager options only available through LLVM option forwarding; integration role is CLI exposure of lower-level optimizer help. Risk: help text can shift, but the selected options are relatively stable.
