# Research: sources/llvm-project/clang/test/CodeGenHIP/lit.local.cfg

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenHIP/lit.local.cfg`
- Purpose: local lit config for HIP codegen tests.
- Key items: `config.suffixes = [".cpp", ".hip"]`.
- Role/risk/study: limits test discovery to HIP-relevant suffixes.
