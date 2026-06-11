# Research: sources/llvm-project/clang/test/CodeGen/xray-customevent.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/xray-customevent.cpp`
Event-lowering test showing custom events are emitted only in instrumented functions and along both conditional branches when present. Key functions are `alwaysInstrument`, `neverInstrument`, `conditionalInstrument`; integration role is builtin gating by effective XRay instrumentation state.
