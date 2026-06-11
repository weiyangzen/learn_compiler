# Research: sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/bpf.c

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Misc/target-invalid-cpu-note/bpf.c`
BPF invalid CPU note test; expected CPUs are just `generic`, `v1..v4`, `probe`. Minimal scope, but important for frontend/backend agreement. Risk/study: small list makes accidental regressions obvious.
