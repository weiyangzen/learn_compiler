# Research: sources/llvm-project/clang/test/CodeGen/xray-typedevent.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/xray-typedevent.cpp`
Typed-event counterpart to `xray-customevent.cpp`, checking emission only in effectively instrumented functions and along both branches. The event type integer is local data; the real integration surface is builtin gating.
