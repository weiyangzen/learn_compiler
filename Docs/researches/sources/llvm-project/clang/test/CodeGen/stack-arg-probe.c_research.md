# Research: sources/llvm-project/clang/test/CodeGen/stack-arg-probe.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/stack-arg-probe.c`
Purpose: tests the frontend marker for disabling stack argument probes on Windows targets. With `-mno-stack-arg-probe`, even empty `test1` should carry `"no-stack-arg-probe"`; without it, that attribute must be absent. Integration role is function attribute emission; risk is silent loss of a target ABI control knob.
