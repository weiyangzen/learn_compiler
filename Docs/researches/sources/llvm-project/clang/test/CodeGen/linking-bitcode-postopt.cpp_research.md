# Research: sources/llvm-project/clang/test/CodeGen/linking-bitcode-postopt.cpp

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/linking-bitcode-postopt.cpp`
Purpose: tests pipeline construction for `-mlink-builtin-bitcode-postopt`. It checks whether `LinkInModulesPass` appears in the printed pass pipeline under positive, negative, and last-option-wins combinations. Dependencies are AMDGPU target registration and `-mllvm -print-pipeline-passes`. Integration role: protects pass-manager setup, not IR semantics. Risk: order/precedence of enabling and disabling flags is explicitly part of the test.
